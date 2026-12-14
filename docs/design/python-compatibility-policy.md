# Cleanup and compatibility contract

## Baseline and purpose

The compatibility baseline is Python controller release `0.15.0` at commit [`f14d860`](https://github.com/azimuth-cloud/cluster-api-janitor-openstack/tree/f14d86013d78ac3a4b07f5a2669a8f49590e13ca).
Go retains its finalizer and resource ownership conventions, with the corrections described below.

Current support is limited to:

- CAPO `OpenStackCluster` `v1beta1` objects
- CAPI `Cluster` `v1beta1` objects for owner lifecycle and pause watches
- one same-namespace Secret referenced directly by `spec.identityRef`
- an explicit `v3applicationcredential` entry in the selected `clouds.yaml` cloud
- the OpenStack resource types and exact selectors used by the Python controller

Unsupported input is rejected before any OpenStack discovery or deletion request.

The configurable cleanup policies are:

- whether matching volumes and snapshots are deleted
- whether the dedicated application credential and Secret are deleted

There is no Janitor CRD, cleanup-skip option or force-finalize policy.

## Supported behavior

| Area | Go controller contract |
| --- | --- |
| Watched resource | Watch `OpenStackCluster` objects in all namespaces |
| Finalizer | Keep the exact `janitor.capi.stackhpc.com` value so the Go controller can adopt Python-managed objects |
| Cleanup trigger | Start only after `deletionTimestamp` is set and the Janitor finalizer is present |
| Cluster name | Prefer `cluster.x-k8s.io/cluster-name`; otherwise use `OpenStackCluster.metadata.name` |
| Identity source | Resolve only the same-namespace direct Secret named by `spec.identityRef.name`; accept `Secret` and the legacy empty type on an already-admitted migration object, and reject every other type before a cloud call |
| Cloud selection | Use required `identityRef.cloudName`; an already-admitted migration object with an empty value may use `openstack` |
| Authentication | Require explicit `v3applicationcredential` with complete application credential fields |
| Project boundary | Require a non-empty project ID in the authenticated token and use only that project |
| Endpoint selection | Honor `interface`, defaulting to `public`, and `region_name` from the selected cloud when configured |
| TLS | Honor `verify` and optional `cacert` bytes from the Secret |
| Request timeout | Use 60 seconds |
| Cinder catalog | Try `volumev3`, then `block-storage`; fail if neither has a usable endpoint |
| Floating IP | Keep the exact Python description prefix and cluster-name suffix |
| Service load balancer | Select `kube_service_<cluster>_` names independently of CAPO API server LB state; preserve protected shared LBs |
| Service security group | Keep the exact Python description prefix and cluster-name suffix |
| Volume and snapshot | Keep the exact cluster metadata, volume policy, and case-sensitive volume keep rule |
| Resource order | Complete the read-only shared-LB/FIP preflight, then process floating IP, load balancer, security group, snapshot, and volume phases |
| Credential policy | Exact `janitor.capi.stackhpc.com/credential-policy: delete` authorizes deletion of the selected direct application credential and its Secret |
| Last-finalizer rule | Begin the credential transition only when the Janitor finalizer is the only remaining finalizer |
| Missing identity | Retain the finalizer, report the blocked cleanup, and retry |
| Exact selected-resource DELETE `404` | Treat the already-selected resource as absent; inventory and endpoint `404` responses remain errors |
| Other OpenStack errors | Retain the finalizer and retry through controller-runtime |

## Cluster name ownership boundary

The cluster name must match OCCM and Cinder CSI and be unique within its OpenStack project.
The selectors do not use an immutable workload-cluster UID, so duplicate names can match another cluster's resources.
An empty name blocks discovery.
See the [ownership rules](resource-ownership-matrix.md#outer-boundary) for name resolution and exact selectors.

## Load balancer correction and shared ownership

Go checks workload load balancers independently of CAPO API server LB state.
The [Python gate](https://github.com/azimuth-cloud/cluster-api-janitor-openstack/pull/218) could leave workload LBs behind.
Its [later removal](https://github.com/azimuth-cloud/cluster-api-janitor-openstack/pull/261) also ignored Octavia list failures; Go returns those errors.

The legacy `kube_service_<cluster>_` name prefix selects candidates.
OCCM ownership tags then determine whether the LB is shared with another cluster.
A foreign or malformed reserved tag preserves the LB and its VIP floating IP.
When tags are read successfully and contain no reserved ownership tag, the legacy name selector applies.
Pool members and ports are not ownership evidence.

Complete LB, tag, VIP port and floating-IP inventories are required before mutation.
The [shared-LB rules](resource-ownership-matrix.md#shared-load-balancer-floating-ip) define the tag checks and FIP associations.

## Octavia capability and error handling

A successful complete inventory with no matching LB is a normal no-op.
An inventory failure is not evidence that no LB exists.
There is no configurable LB skip policy.

| Observation | Result |
| --- | --- |
| The catalog has no `load-balancer` service or the selected region or interface has no endpoint | Block and retain the finalizer |
| Any Octavia inventory, list, pagination, extraction, tag, or association failure | Block and retain the finalizer |
| Exact DELETE `404` for an already-selected LB | Treat the LB as absent and continue verification |
| A selected LB remains after an accepted delete | Requeue and verify again |

## Application credential cleanup

Application credential deletion is the last OpenStack operation.
If resource cleanup fails or inventory is incomplete, the controller retains the credential, Secret and finalizer for retry.

The credential transition requires all of the following:

- the direct Secret has exact `credential-policy: delete`
- the selected cloud is the same explicit `v3applicationcredential` cloud used for cleanup
- the Janitor finalizer is the only remaining finalizer
- a fresh complete inventory verifies that no owned resource remains
- no other `OpenStackCluster` in the same namespace directly references the Secret

When the annotation is absent or is not exact `delete`, the application credential and Secret are preserved.
The delete annotation is for a Secret and application credential dedicated to this cluster.

Before saving the first checkpoint, the controller lists `OpenStackCluster` objects directly from the API server.
A different object UID in the same namespace with the same `identityRef.name` and type `Secret` or an empty type counts as another reference.
The check includes paused and deleting clusters and does not require a matching `cloudName`.
If another reference exists, the controller preserves the credential and Secret and removes only its own finalizer after resource cleanup and the usual input and finalizer checks.
It does not create a checkpoint in this case.
A list failure returns an error and retains the finalizer without deleting the credential or Secret.

Cleanup progress is stored in the `janitor.capi.stackhpc.com/credential-cleanup` annotation on the `OpenStackCluster`:

1. after fresh complete inventory is empty and the Janitor is the sole finalizer, record `credentialDeleteStarted`, then return
2. delete the exact application credential; on exact `204` or an exact bound-credential `404`, record `secretDeleteStarted`, then return
3. delete the recorded Secret with a UID precondition, then remove the Janitor finalizer with a later conflict-safe patch

The checkpoint binds the cluster UID and effective name, normalized Keystone authority, project and region, direct Secret UID, selected cloud, exact application credential ID, and resolved cleanup policies.
It contains no Secret data.

On resume, the controller checks for other references again before each credential or Secret DELETE.
Another reference leaves the checkpoint and finalizer in place and defers further deletion with a five-second requeue.

An application credential DELETE `401`, `403`, timeout, rate limit, server error, or unclassified response does not advance the checkpoint.
The controller retains the Secret and finalizer, reports blocked cleanup, and retries the exact operation or waits for manual recovery.
An initial authentication failure, catalog failure, or Keystone base-URL `404` never proves that the credential is absent.

A missing Secret before `secretDeleteStarted` blocks cleanup.
A missing Secret after `secretDeleteStarted` is an idempotent completion of the recorded Secret deletion.
Before `credentialDeleteStarted`, a valid change within the same ownership boundary requires full verification again.
At or after `credentialDeleteStarted`, any binding change remains blocked for manual recovery.

The reference check covers only direct Secret references in the same namespace.
It does not resolve `ClusterIdentity` references or find the same application credential copied into other Secrets.
Reference checks and deletion are separate API calls; do not create or rebind references after credential cleanup starts.
If two clusters are deleted concurrently, both may observe the other reference, preserve the credential and Secret, and finish their own cleanup, leaving the shared credential and Secret for manual cleanup.

## Retry and change control

Reconcile must never sleep, poll in a loop, or write retry annotations.
Expected waits use `RequeueAfter`; operational failures return errors for bounded per-object workqueue backoff.
No timeout or automatic force-finalize path may convert unknown cleanup into success.

Changes to cleanup scope require ownership tests, migration review and maintainer agreement.
