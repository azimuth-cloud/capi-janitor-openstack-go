# Development

## Prerequisites

Use the Go version declared in [go.mod](../go.mod).
The Makefile and CI read that file for the container builder and release toolchain.
Docker is needed for local image builds and Helm snapshot tests; Docker Buildx is needed for multi-architecture publication.

Review Kubernetes, controller-runtime, CAPI and CAPO upgrades together and test the combination with controller and OpenStack tests.

## Build and test

```sh
go build ./...
make check-build-config fmt-check vet test-unit
make test-envtest
```

Unit tests use in-memory or HTTP fixtures and do not require OpenStack credentials.
Envtest starts an isolated Kubernetes API server and etcd and installs the CAPI and CAPO CRDs from the module versions in `go.mod`.
It does not use your current Kubernetes context.
The first run downloads the required tools and API server binaries.

`make test` regenerates manifests and code, then runs unit tests and envtest.
After changing API types or RBAC markers, run `make manifests generate` and commit the generated changes.
Do not edit generated files directly.
Run `make fmt` to format Go changes.

For chart changes, follow the [Helm snapshot instructions](../CONTRIBUTING.md#helm-template-snapshots).
`make test-e2e` uses a dedicated Kind cluster; it is separate from the [real OpenStack acceptance tests](integration-testing.md).
Never use an existing development or production cluster as the e2e test cluster.

## Container images

Build an image for the local machine's architecture and check the executable:

```sh
make docker-build IMG=controller:dev
docker run --rm --read-only --user 65532:65532 controller:dev --help
```

The Dockerfile builds a static Linux binary and uses a non-root distroless runtime with CA certificates for OpenStack HTTPS.
Published images support `linux/amd64` and `linux/arm64`.
Use `PLATFORM=linux/amd64` or `PLATFORM=linux/arm64` for a single-platform build.

To build and push both architectures, replace the example registry and tag below:

```sh
make docker-buildx IMG=registry.example.com/team/janitor:dev
```

`make docker-save` exports a local image for Kind, and `make sbom IMG=<published-image>` scans a registry image into a CycloneDX SBOM.
See `make help` for output paths and other targets.
Release publication and vulnerability checks are described in [Releasing and versioning](releasing.md).

## Running the controller locally

`make run` connects to the management cluster selected by your current kubeconfig.
It can make real OpenStack deletion requests using the Secrets referenced by deleting `OpenStackCluster` objects.
Use an isolated management cluster and project, and stop any installed Janitor before running a second controller against the same objects.

## Code layout and responsibilities

| Location | Responsibility |
| --- | --- |
| `cmd/` | Manager, scheme registration, flags and controller setup |
| `internal/controller/` | Kubernetes watches, finalizers, policies and credential checkpoints |
| `internal/cleanup/` | Resource ownership, deletion order and cleanup outcomes |
| `internal/openstack/` | Gophercloud authentication and typed OpenStack service adapters |
| `chart/` | Helm templates, values and snapshot tests |
| `config/` | Kustomize deployment, RBAC and optional metrics configuration |
| `test/integration/` | Real OpenStack fixtures and Azimuth acceptance tests |
| `hack/` | Build and publication workflow checks |

Keep controller-runtime and Gophercloud dependencies out of `internal/cleanup`.
Use public CAPI and CAPO API packages rather than provider internals.
Use Gophercloud for authentication, endpoint selection, pagination and service operations.

Reconciliation must be idempotent and must not sleep or poll in a loop.
Return `RequeueAfter` for expected waits and errors for operational failures.
Patch only Janitor-owned metadata with current input and conflict checks, and preserve other controllers' finalizers and annotations.
`OpenStackCluster.status` belongs to CAPO; report Janitor progress through logs, Events and metrics.

Follow the [cleanup contract](design/python-compatibility-policy.md) and [resource ownership rules](design/resource-ownership-matrix.md) when changing cleanup code.

## Finding the tests

| Behavior | Tests |
| --- | --- |
| Ownership, shared resources and deletion order | [Cleanup domain tests](../internal/cleanup/runner_test.go) |
| Authentication, HTTP responses and service adapters | [OpenStack packages](../internal/openstack/) |
| Reconciliation and finalizer handling | [Controller tests](../internal/controller/openstackcluster_controller_test.go) |
| Credential checkpoint recovery | [Credential tests](../internal/controller/credential_cleanup_test.go) and [envtest](../internal/controller/credential_envtest_test.go) |
| Pause, watches and concurrent Kubernetes updates | [Lifecycle tests](../internal/controller/lifecycle_test.go) and [envtest](../internal/controller/lifecycle_envtest_test.go) |
| Cloud cleanup and Python migration | [Integration guide](integration-testing.md) and [migration guide](migration.md) |

## Observability

The controller emits `CleanupSucceeded` and `CleanupFailed` Events on `OpenStackCluster` objects and logs cleanup errors.
The `capi_janitor_cleanups_total` Prometheus counter has a `result` label with `success` or `failure` values.

Metrics are disabled by default with `--metrics-bind-address=0`.
The Helm chart does not currently enable a metrics endpoint or install a ServiceMonitor.
The Kustomize configuration contains the optional metrics resources; review its endpoint, authentication and TLS settings before enabling scraping.
