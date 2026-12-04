# cluster-api-janitor-openstack

`cluster-api-janitor-openstack` is a Kubernetes operator that cleans up resources
created in [OpenStack](https://www.openstack.org/) by the
[OpenStack Cloud Controller Manager (OCCM)](https://github.com/kubernetes/cloud-provider-openstack/blob/master/docs/openstack-cloud-controller-manager/using-openstack-cloud-controller-manager.md)
and the
[Cinder CSI plugin](https://github.com/kubernetes/cloud-provider-openstack/blob/master/docs/cinder-csi-plugin/using-cinder-csi-plugin.md)
for Kubernetes clusters created with the
[Cluster API OpenStack infrastructure provider (CAPO)](https://github.com/kubernetes-sigs/cluster-api-provider-openstack).

The operator watches `OpenStackCluster` resources in every namespace and removes dangling OpenStack resources when deletion starts.
These resources include floating IPs, load balancers, security groups, Cinder volumes, and Cinder snapshots.
When its Secret requests deletion, the operator also deletes the application credential and Secret after resource cleanup.

> [!IMPORTANT]
> This repository is still working toward the replacement release criteria.
> The [roadmap](ROADMAP.md) tracks implementation status.
> The [Python compatibility policy](docs/design/python-compatibility-policy.md) defines the settled target contract.
> A documented target is not a claim that the current runtime path already implements it.

## Current build inputs

The Kubernetes, CAPI, and CAPO support matrix has not yet been validated for a replacement release.
The current source builds against these versions:

| Dependency            | Current version |
| --------------------- | --------------- |
| Go                    | 1.26.11         |
| Kubernetes Go modules | 0.36.2          |
| CAPO API module       | 0.14.6          |
| controller-runtime    | 0.24.1          |
| Helm                  | 3.8+            |

## How it works

The operator uses Gophercloud to clean up OpenStack resources.

1. When an `OpenStackCluster` is created, the operator adds its finalizer
   (`janitor.capi.stackhpc.com`) to the resource.
2. When the `OpenStackCluster` is marked for deletion (`deletionTimestamp` set), the operator authenticates to OpenStack using the credential referenced by `spec.identityRef` and selects owned resources using the documented name, description, and metadata rules.
3. The cluster name is taken from the `cluster.x-k8s.io/cluster-name` label if
   present, falling back to `metadata.name`.
4. After the required OpenStack resources are verified absent, the operator applies the configured application credential and Secret policy.
5. The finalizer is removed only after every required phase completes.
   Expected OpenStack waits are requeued.
   Failures retain the finalizer.

> **Why a finalizer instead of a cleanup job?**
>
> Some load balancers created by OCCM hold references to the cluster network, which prevents the Cluster API OpenStack provider from deleting that network.
> Cleanup runs _before_ the network is torn down and _after_ all machines are gone.
> This avoids the deadlock and eliminates any race with OCCM while it is still running.

## Resources cleaned up

| OpenStack service | Resources                                                                                         |
| ----------------- | ------------------------------------------------------------------------------------------------- |
| Neutron           | Floating IPs associated with Kubernetes Services of type `LoadBalancer`                           |
| Octavia           | Load balancers with name prefix `kube_service_<cluster>_`, except LBs shared with another cluster |
| Neutron           | Security groups matching the OCCM naming convention                                               |
| Cinder            | Volumes provisioned by the Cinder CSI (configurable, see below)                                   |
| Cinder            | Snapshots carrying the matching Cinder cluster metadata                                           |
| Keystone          | The selected application credential, when its Secret requests deletion                           |

A matching load balancer with one or more reserved OCCM tags remains eligible for deletion when every reserved tag belongs to the target cluster, including when several Services in that cluster share it.
A foreign or malformed reserved tag preserves the load balancer and its VIP floating IP.
When a complete tag result has no reserved OCCM tag, the legacy name selector still determines eligibility.
An unavailable Octavia endpoint or an incomplete inventory blocks cleanup and retains the finalizer.
A complete inventory with no matching load balancer completes normally.
See the [shared load balancer ownership rules](docs/design/resource-ownership-matrix.md#shared-load-balancer-floating-ip) and [Octavia error handling](docs/design/python-compatibility-policy.md#octavia-capability-and-error-handling).

## Configuration

### Volume deletion policy

Cinder volumes are deleted by default. This can be changed at two levels:

**Operator default** (via Helm):

```sh
helm upgrade ... --set defaultVolumesPolicy=keep
```

**Cluster override** (annotation on `OpenStackCluster`):

```yaml
apiVersion: infrastructure.cluster.x-k8s.io/v1beta1
kind: OpenStackCluster
metadata:
  name: my-cluster
  annotations:
    janitor.capi.stackhpc.com/volumes-policy: 'keep' # or "delete"
```

> Any value other than `delete` means volumes will be kept.

**Volume override** (set directly on the OpenStack volume):

```sh
openstack volume set --property janitor.capi.azimuth-cloud.com/keep=true <volume>
```

Any value other than `true` does not opt the volume out.
It remains eligible when the cluster volume policy is `delete` and the ownership metadata matches.
This property does not protect snapshots with matching cluster metadata.

### Retry delay

Operational failures use exponential workqueue backoff for each object, starting at one second.
The configurable value is the maximum delay and defaults to 60 seconds.
Expected deletion waits use a short requeue and do not block a controller worker.
The configured value must be a positive integer number of seconds.

```sh
helm upgrade ... --set retryDefaultDelay=120
```

### Pause and resume

The controller skips finalizer changes and cleanup while the `cluster.x-k8s.io/paused` annotation is present on the `OpenStackCluster` or its owning CAPI `Cluster`.
The owning Cluster's `spec.paused` field has the same effect.
Removing the pause triggers reconciliation through the Cluster or OpenStackCluster watch.
Changes to the referenced Secret also trigger reconciliation.
The Secret watch caches metadata only, and credential data is read directly from the API server.
Helm and Kustomize deployments enable leader election so one replica handles reconciliation.

### Environment variables

| Variable                              | Default  | Description                                |
| ------------------------------------- | -------- | ------------------------------------------ |
| `CAPI_JANITOR_DEFAULT_VOLUMES_POLICY` | `delete` | Default volume policy for the operator     |
| `CAPI_JANITOR_RETRY_DEFAULT_DELAY`    | `60`     | Maximum workqueue backoff delay in seconds |

## Installation

### OpenStack credentials

The release bundle does not include OpenStack credentials.
The replacement release supports CAPO `OpenStackCluster` `v1beta1` objects that reference a direct Secret in the same namespace through `spec.identityRef`.
The Secret must contain `clouds.yaml` and may contain a custom `cacert`.
`spec.identityRef.cloudName` selects the cloud entry.
For an existing object that Kubernetes accepted before `cloudName` became required, an empty value uses `openstack` for migration compatibility.
The selected cloud must use explicit `v3applicationcredential` authentication.
Other identity sources, authentication types, and API versions are outside the replacement release.

The Secret annotation `janitor.capi.stackhpc.com/credential-policy: delete` opts into deletion of the selected application credential and the referenced Secret.
Deletion starts only after a fresh, complete inventory shows that the other owned resources are absent and the Janitor finalizer is the only finalizer.
A missing annotation or any value other than the exact value `delete` keeps the application credential and Secret.
The annotation is for a Secret and application credential dedicated to this cluster. Do not set it on shared credentials.
Before the first checkpoint, the controller checks whether another `OpenStackCluster` in the same namespace directly references the Secret.
If so, it preserves the credential and Secret and finishes this cluster's cleanup after the usual input and finalizer checks.
Once a checkpoint exists, another reference instead defers further deletion and retains the checkpoint and finalizer.
Do not add or change references to that Secret after credential cleanup starts.

Progress is stored in the `janitor.capi.stackhpc.com/credential-cleanup` annotation on the `OpenStackCluster`:

1. After resource verification, save `credentialDeleteStarted`.
2. Delete the recorded credential. A `204` or `404` for that credential allows the controller to save `secretDeleteStarted`.
3. Delete the recorded Secret with UID and resource version preconditions. Remove the finalizer on a later reconciliation after the Secret is absent.

The checkpoint contains identifiers and cleanup policies. Credentials stay in the Secret.
After `secretDeleteStarted`, the controller resumes without authenticating to OpenStack.
Changes to the recorded identity or cleanup policies stop cleanup.
A missing Secret before that phase also blocks cleanup.

If the credential DELETE succeeds but its response or the next checkpoint write is lost, the old checkpoint remains.
Authentication failure on retry does not prove deletion, so the controller retains the Secret and finalizer for manual recovery.
Confirm resource absence and the exact recorded credential's deletion before resolving that state.
See the [application credential cleanup policy](docs/design/python-compatibility-policy.md#application-credential-cleanup) for the full deletion and recovery rules.

Do not add credentials to the release bundle or commit them to the repository.

Install a published chart version from Quay with Helm 3.8 or later.
Replace `<version>` with the chart version, without the release tag's leading `v`.
New chart builds use controller images from `quay.io/azimuth/capi-janitor-openstack-go`.
Previously published releases keep their existing image references.

```sh
helm upgrade \
  cluster-api-janitor-openstack \
  oci://quay.io/azimuth/cluster-api-janitor-openstack-charts/cluster-api-janitor-openstack \
  --install \
  --version <version>
```

## Development

Release tags, artifact version mapping, the stability notice before `v1`, and the publication workflow are documented in [Releasing and versioning](docs/releasing.md).

Image publication uses the Azimuth shared action for multi-architecture builds, Grype scanning, and image signing.
Native smoke tests run after the shared action succeeds.
See [Image vulnerability checks](docs/releasing.md#image-vulnerability-checks) for the scan policy.

### Build

```sh
go build ./...
```

### Run tests

```sh
go test ./...        # Unit tests
make test           # Generated files, formatting, vet, unit tests, and envtest
make test-envtest   # Controller integration tests only
```

Envtest starts its own API server and etcd and installs the OpenStackCluster and Cluster CRDs from the CAPO and CAPI versions in `go.mod`.
It does not use an existing cluster.
These tests require the `envtest` build tag and run in a separate CI job.
They cover finalizer conflicts, pause and resume, Secret changes, checkpoint restarts, and Secret replacement.
OpenStack calls in these tests use a test session. Tests against a real cloud are still required before release.

The existing Azimuth integration workflow also runs the [Janitor acceptance tests](docs/integration-testing.md).
It keeps the normal Kubernetes cluster tests and adds real OpenStack fixtures to check resource deletion, shared load balancer preservation, volume policies, and application credential cleanup.
The additional checks use the Go controller deployed by the workflow. They do not run during `make test`.

Current test evidence and the gaps that aggregate coverage cannot close are tracked in the [roadmap](ROADMAP.md#final-result).

### Lint and format

```sh
go fmt ./...
go vet ./...
```

### Makefile targets

```sh
make help          # list all targets
make generate      # regenerate DeepCopy methods
make manifests     # regenerate CRD/RBAC YAML
make fmt           # go fmt
make vet           # go vet
make test          # unit tests and isolated envtest (excludes e2e)
make build         # go build ./cmd/main.go
```

## Building the OCI image

### Nix builds for multiple architectures and SBOM

CI uses `nix-build` for Nix builds.
The `tests` derivation runs `go fmt`, `go vet`, and the full unit test suite inside the Nix sandbox.
It does not require an external toolchain.

```sh
# CI check: go fmt + go vet + unit tests
nix-build nix -A tests

# Build the manager binary only
nix-build nix -A manager          # amd64
nix-build nix -A manager-arm64    # arm64 (cross-compiled from amd64)

# Build the OCI images
nix-build nix -A image            # amd64
nix-build nix -A image-arm64      # arm64 (cross-compiled from amd64)

# Generate the CycloneDX SBOM
nix-build nix -A sbom
nix-build nix -A sbom-arm64
```

Each image is a `docker-archive` tarball tagged with its own `architecture`. CI
pushes both under temporary `<sha>-<arch>` tags and joins them into a
`linux/amd64` + `linux/arm64` manifest list. To check a build locally:

```sh
skopeo inspect --config docker-archive:image-arm64.tar.gz | jq .architecture
```

> **`nix/nixpkgs.nix`** currently follows the moving `nixos-26.05` branch.
> Pinning an immutable revision and hash remains release work.
>
> **`vendorHash`** in `nix/default.nix` pins the Go dependency source.
> Run `nix-build nix -A manager` after a `go.mod` change.
> The build will fail and print the new hash to use.

Both binaries are static (`CGO_ENABLED=0`), so the images contain no libc. The
arm64 build overrides `GOARCH` instead of using `pkgsCross`, which would link
against the target glibc and add ~50 MB to the image.

## Observability

The manager exposes metrics and emits Kubernetes Events.
Deployment parity remains a [release task](ROADMAP.md#replacement-release-work).

### Prometheus metrics

| Metric                        | Labels                      | Description            |
| ----------------------------- | --------------------------- | ---------------------- |
| `capi_janitor_cleanups_total` | `result="success\|failure"` | Total cleanup attempts |

### Kubernetes events

| Reason             | Type    | Emitted when                           |
| ------------------ | ------- | -------------------------------------- |
| `CleanupSucceeded` | Normal  | OpenStack purge completed successfully |
| `CleanupFailed`    | Warning | OpenStack purge returned an error      |

## Project layout

```
cmd/                        # Operator entry point
internal/
  cleanup/                  # Cleanup policy, outcomes, and service interfaces
  controller/               # Reconciler, metrics, config
  openstack/                # Authentication and resource cleanup
    network/                # Typed Neutron service
    loadbalancer/           # Typed Octavia service
    volume/                 # Typed Cinder service
    identity/               # Typed Keystone service
chart/                      # Helm chart
  templates/
  tests/                    # helm-unittest tests
nix/                        # Nix OCI build + SBOM (no Flake)
config/                     # Kustomize bases (RBAC, manager, Prometheus)
test/e2e/                   # Full workflow test suite (Ginkgo)
```
