# Go Cluster API Janitor for OpenStack

A Kubernetes controller written in Go that removes OpenStack resources left behind when a [Cluster API Provider OpenStack (CAPO)](https://github.com/kubernetes-sigs/cluster-api-provider-openstack) cluster is deleted.

The Janitor runs in the management cluster alongside CAPI and CAPO.
It watches `OpenStackCluster` resources and removes matching resources created by the [OpenStack Cloud Controller Manager (OCCM)](https://github.com/kubernetes/cloud-provider-openstack) and Cinder CSI before releasing its finalizer.
This lets CAPO finish deleting the cluster infrastructure.

It is a rewrite of the [Python OpenStack Janitor](https://github.com/azimuth-cloud/cluster-api-janitor-openstack) and keeps its finalizer and cleanup conventions.

> [!WARNING]
> The `v0.x.y` series is not yet considered stable for production.
> Test cleanup and migration in your environment before adoption.
> When replacing Python, stop it before starting Go and follow the [migration guide](docs/migration.md).

## Cleanup scope

The Janitor selects resources using the cluster name and OCCM or Cinder CSI ownership fields.
It uses `cluster.x-k8s.io/cluster-name`, falling back to `OpenStackCluster.metadata.name`.
Workload cluster names must be unique within an OpenStack project.

| Service | Resources |
| --- | --- |
| Neutron | Service floating IPs and security groups matching the OCCM ownership conventions |
| Octavia | Workload load balancers named `kube_service_<cluster>_*` and their child resources |
| Cinder | Matching CSI volumes and snapshots, subject to the volume policy |
| Keystone / Kubernetes | The selected application credential and its Kubernetes Secret, only when explicitly requested |

Load balancers shared with another cluster, or carrying malformed reserved ownership tags, are preserved with their VIP floating IPs.
Incomplete inventories and API errors retain the finalizer so cleanup can be retried.
Cleanup is limited to these resources and ownership rules; CAPO manages the remaining cluster infrastructure.
See the [resource ownership rules](docs/design/resource-ownership-matrix.md) for the exact selectors and preservation rules.

## Requirements

- A management cluster with CAPI and CAPO installed, serving CAPI `Cluster` and CAPO `OpenStackCluster` `v1beta1` APIs.
- A direct Secret in the `OpenStackCluster` namespace, referenced by `spec.identityRef.name`.
  It must contain `clouds.yaml` with explicit `auth_type: v3applicationcredential` in the cloud selected by `spec.identityRef.cloudName`.
  A custom CA may be provided as `cacert` in the same Secret.
- Credentials with access to the relevant Neutron, Octavia and, when volume cleanup is enabled, Cinder operations.
  An unavailable Octavia endpoint blocks cleanup even when no matching load balancer is expected.
- Helm 3.8 or later for OCI chart installation, and a `linux/amd64` or `linux/arm64` node for the published image.

Other identity sources, authentication methods and OpenStackCluster API versions are not supported.
See the [compatibility policy](docs/design/python-compatibility-policy.md) for identity validation and the legacy empty-cloud-name fallback.
The versions in [go.mod](go.mod) are build dependencies, not a tested runtime support matrix.

## Installation

For a new installation, install the chart from Quay into the management cluster.
The example uses chart `0.1.1`.
Chart versions omit the leading `v` used by Git tags and controller image tags.

```sh
helm upgrade --install cluster-api-janitor-openstack \
  oci://quay.io/azimuth/cluster-api-janitor-openstack-charts/cluster-api-janitor-openstack \
  --version 0.1.1 \
  --namespace capi-janitor-system \
  --create-namespace \
  --wait
```

The chart installs the controller and its RBAC.
The controller watches all namespaces, and the chart enables leader election.

| Artifact | Location |
| --- | --- |
| Controller image | `quay.io/azimuth/capi-janitor-openstack-go` |
| OCI Helm chart | `quay.io/azimuth/cluster-api-janitor-openstack-charts/cluster-api-janitor-openstack` |
| Binary archives and installation YAML | [GitHub Releases](https://github.com/azimuth-cloud/capi-janitor-openstack-go/releases) |

See [Releasing and versioning](docs/releasing.md) for artifact versions and older registry references.

## Configuration

The chart's [values.yaml](chart/values.yaml) lists the Helm settings.

### Volume deletion policy

**The default is to delete matching Cinder volumes and snapshots.**
Set `defaultVolumesPolicy=keep` to keep them by default.
An annotation on an individual `OpenStackCluster` overrides this default:

```yaml
metadata:
  annotations:
    janitor.capi.stackhpc.com/volumes-policy: "keep"
```

Only the exact value `delete` enables volume and snapshot cleanup; every other policy value keeps them.
To preserve one volume, set its OpenStack metadata:

```sh
openstack volume set --property janitor.capi.azimuth-cloud.com/keep=true <volume>
```

Only the exact value `true` preserves that volume.
This property does not preserve snapshots carrying matching cluster metadata.

### Application credentials

The application credential and Secret are kept by default.
To delete both after resource cleanup and the other finalizers complete, set `janitor.capi.stackhpc.com/credential-policy: delete` on the Secret.
Use this only for a credential and Secret dedicated to that cluster.
The controller checks other direct Secret references in the same namespace, but cannot find copies of the credential in other Secrets or outside Kubernetes.
See the [credential cleanup policy](docs/design/python-compatibility-policy.md#application-credential-cleanup) for checkpoints and recovery.

### Retry and pause

Operational errors use per-object exponential workqueue backoff, capped by `retryDefaultDelay` in seconds (default `60`).
Janitor pauses when `cluster.x-k8s.io/paused` is present on the `OpenStackCluster` or its owning CAPI `Cluster`, or when the owning Cluster's `spec.paused` is true.

| Environment variable | Default | Purpose |
| --- | --- | --- |
| `CAPI_JANITOR_DEFAULT_VOLUMES_POLICY` | `delete` | Default Cinder cleanup policy |
| `CAPI_JANITOR_RETRY_DEFAULT_DELAY` | `60` | Maximum workqueue backoff in seconds |

## Observability

The controller emits `CleanupSucceeded` and `CleanupFailed` events on the `OpenStackCluster`.
The Helm chart leaves the metrics endpoint disabled by default.
See [observability](docs/development.md#observability) for logs, events and metrics.

## Development

Use the Go version declared in `go.mod`.
See the [development guide](docs/development.md) for Docker builds, isolated API tests and local controller runs.

```sh
make test-unit       # Unit tests without a Kubernetes cluster
make test-envtest    # Controller tests with an isolated API server and etcd
make docker-build   # Build the Linux controller image using the Dockerfile
```

See [integration testing](docs/integration-testing.md) for OpenStack cleanup and migration checks.

## Contributing

Contributions, bug reports and feedback are welcome.
See [CONTRIBUTING.md](CONTRIBUTING.md) for issues, pull requests and checks.

## License

[Apache License 2.0](LICENSE).
