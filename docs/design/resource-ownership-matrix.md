# Resource ownership matrix

## Purpose

These rules define which resources Janitor may delete and which it must preserve.
They retain the Python ownership conventions described in the [cleanup contract](python-compatibility-policy.md).

## Outer boundary

Discovery and deletion use the direct application-credential Secret referenced by the `OpenStackCluster`:

- the OpenStack project is the project carried by the authenticated token for the selected credential
- the interface and optional region come from the selected `clouds.yaml` entry
- the cluster name comes from `cluster.x-k8s.io/cluster-name`, falling back to `OpenStackCluster.metadata.name`

The resolved cluster name must match OCCM and Cinder CSI.
Workload cluster names must be unique within one OpenStack project because the OpenStack resources do not carry an immutable workload-cluster UID.
An empty name blocks discovery.
A mismatched name can leave resources behind; a duplicate name can select another cluster's resources.
Selectors use the documented prefixes, suffixes and metadata values, without fuzzy matching.
Project and region scope do not replace the resource selectors below.

## Ownership rules

| Resource | Policy gate | Ownership rule | Delete request |
| --- | --- | --- | --- |
| Neutron floating IP | Always considered during deletion | `description` starts with `Floating IP for Kubernetes external service` and ends with `from cluster <cluster-name>`; protect a FIP attached to a shared LB VIP port | Delete by floating IP ID after the LB/FIP preflight |
| Octavia service load balancer | Independent of CAPO API server LB state | `name` starts with `kube_service_<cluster-name>_`; veto a foreign or malformed reserved tag | Cascade delete by load balancer ID after preflight |
| Neutron service security group | Always considered during deletion | `description` starts with `Security Group for` and ends with `Service LoadBalancer in cluster <cluster-name>` | Delete by security group ID |
| Cinder snapshot | Resolved volume policy is `delete` | Metadata key `cinder.csi.openstack.org/cluster` exactly equals the cluster name | Delete by snapshot ID |
| Cinder volume | Resolved volume policy is `delete` | Exact cluster metadata matches and the keep property is not exactly `true` | Delete by volume ID |
| Keystone application credential | Direct Secret policy is `delete` and the Janitor finalizer is the only finalizer | Exact ID from the selected `v3applicationcredential` cloud entry | Delete for the authenticated user by application credential ID |
| Kubernetes credential Secret | Same gate as application credential cleanup | Only the exact direct application-credential Secret in the `OpenStackCluster` namespace is owned | Delete the recorded Secret with a UID precondition after the qualifying checkpoint outcome |

Use the same ownership rules for discovery, deletion and verification.

## Resources that are not owned by the Janitor

The Janitor does not select any of the following:

- CAPO API server load balancers
- CAPO networks, subnets, routers, router interfaces, ports, or security groups
- CAPO bastions
- servers represented by `OpenStackMachine`
- Cinder resources without the exact cluster metadata
- volumes carrying the exact keep value `true`
- load balancers that do not use the Python `kube_service_<cluster>_` prefix
- floating IPs or security groups with only a partial description match
- a shared load balancer carrying a foreign or malformed reserved `kube_service_` tag, and the floating IP attached to its VIP port
- resources from another OpenStack project or, when configured, region
- any identity object, credential, or Secret other than the exact supported direct application-credential Secret
- SSH keypairs
- general CI leftovers

Project-wide CI garbage collection is outside this controller's scope.

## Selector details and fixtures

The examples below use `demo` as the resolved cluster name.
Each positive fixture passes its resource selector; a separate policy gate may still block deletion.
Each negative fixture should remain untouched.

### Floating IP

Positive:

```text
Floating IP for Kubernetes external service default/web from cluster demo
```

Negative:

```text
Floating IP for Kubernetes external service default/web from cluster demo-2
Floating IP for Kubernetes API from cluster demo
Floating IP for Kubernetes external service default/web for cluster demo
```

The selector allows text between the fixed start and end; it is not a general substring search.

### Service load balancer

Positive:

```text
kube_service_demo_default_web
```

Negative:

```text
kube_service_demo2_default_web
kube_service_demo
demo-kube-service-default-web
demo-control-plane
```

A CAPO API server load balancer is not selected merely because CAPO status contains its ID.

After the name matches, tags act only as a deletion veto.
They do not discover an LB whose name failed the selector.
A target tag must have the complete OCCM form `kube_service_<cluster>_<namespace>_<service>` with non-empty namespace and Service components.
An unclassifiable reserved tag protects the LB.
Pool members, member names, and member ports are not ownership evidence.

Allowed tags for the target cluster:

```text
kube_service_demo_default_web
kube_service_demo_monitoring_ingress
environment=production
```

Any of the following reserved tags protects the whole LB:

```text
kube_service_demo-2_default_web
kube_service_
kube_service_malformed
kube_service_demo_
```

Multiple well-formed target-cluster tags represent Services sharing the LB within the same workload cluster and do not veto deletion.
A well-formed tag for any other cluster preserves the whole LB and its VIP floating IP.

A successfully read empty tag list keeps legacy name-only behavior.
Failure to read every load balancer page and its tags blocks mutation.

### Shared load balancer floating IP

A shared LB exposes one VIP and floating IP to every attached Service.
The FIP description can retain the cluster that first created it.
A matching Python FIP description is therefore insufficient when that FIP is attached to a protected shared LB.

Before deleting any FIP or LB, the controller must complete this read-only preflight:

```text
complete LB and tag inventory
  -> identify protected shared LBs
  -> collect their VIP port IDs
  -> complete FIP inventory and map FIP port IDs
  -> remove protected LB and FIP IDs from owned candidates
  -> begin the normal FIP, LB, and SG phases
```

If a protected LB lacks its VIP port ID, a FIP association cannot be extracted, or either inventory is incomplete, the controller makes no mutation.
A successfully parsed JSON null or empty-string FIP `port_id` means that the FIP is unbound; it is not an extraction failure.
A missing field or type mismatch is unknown and blocks.
The controller distinguishes unknown, unbound and bound FIP associations.

The [Octavia error policy](python-compatibility-policy.md#octavia-capability-and-error-handling) requires a usable endpoint and complete inventory before this preflight can succeed.

The tag and VIP rules follow the [OCCM shared-load-balancer contract](https://github.com/kubernetes/cloud-provider-openstack/blob/openstack-cloud-controller-manager-2.36.1/docs/openstack-cloud-controller-manager/expose-applications-using-loadbalancer-type-service.md#sharing-load-balancer-with-multiple-services).

OCCM service security groups are Service-specific rather than shared with the whole LB.
A target-cluster SG that passes the existing exact description rule remains eligible even when the shared LB and VIP FIP are preserved.

### Service security group

Positive:

```text
Security Group for Service LoadBalancer in cluster demo
```

Negative:

```text
Security Group for Service LoadBalancer in cluster demo-2
Security Group for worker nodes in cluster demo
Group for Service LoadBalancer in cluster demo
Security Group for Service LoadBalancer for cluster demo
```

### Snapshot

Positive metadata:

```yaml
cinder.csi.openstack.org/cluster: demo
```

Negative metadata:

```yaml
cinder.csi.openstack.org/cluster: demo-2
```

Missing metadata is also negative.
Snapshot selection has no independent keep property.
A keep property on a related volume does not remove a matching snapshot from the candidate set.

### Volume

Positive metadata:

```yaml
cinder.csi.openstack.org/cluster: demo
```

Negative because it belongs to another cluster:

```yaml
cinder.csi.openstack.org/cluster: demo-2
```

Negative because it is explicitly kept:

```yaml
cinder.csi.openstack.org/cluster: demo
janitor.capi.azimuth-cloud.com/keep: "true"
```

The keep comparison is case-sensitive.
Values such as `True`, `1`, or `yes` do not preserve the volume.

### Application credential

The controller uses the exact `application_credential_id` from the `clouds.yaml` entry used to authenticate cleanup.
The [credential cleanup policy](python-compatibility-policy.md#application-credential-cleanup) defines deletion gates, shared Secret checks and restart checkpoints.

## Discovery and deletion rules

Every resource service must list all pages before cleanup can be declared complete.
A pagination or extraction error makes inventory incomplete and must retain the finalizer.
For FIP and LB cleanup, the cross-service preflight above must complete before the first mutation.

Keep selectors as pure functions and pass selected IDs to deletion code.

An already-selected resource that is now absent counts as complete.
A `NotFound` response does not authorize deletion of a resource that never passed the selector.

## Required test shape

Each selector needs:

- one straightforward positive fixture
- a positive fixture found on a later pagination page
- a different-cluster negative fixture
- a partial-match negative fixture
- an empty or missing-field negative fixture
- a candidate in an unselected project or region at the service boundary

Load balancer coverage additionally needs:

- target-cluster tags that allow deletion
- a foreign reserved tag that preserves both the LB and its VIP FIP
- an empty tag list that uses the legacy name selector
- malformed reserved tags
- missing protected-LB VIP facts, FIP association extraction errors, and later-page failures that prevent all mutation

The composed OpenStack end-to-end test should create at least one owned resource and one similar non-owned resource.
The test passes only when the owned resource is removed and the non-owned resource remains.

## Changing an ownership rule

A change to an ownership rule needs:

- a written reason for changing the selector
- examples of resources newly included and newly excluded
- evidence that the new selector identifies ownership reliably
- positive and negative fixtures
- an upgrade and rollback assessment
- maintainer agreement before implementation
