# Releasing and versioning

Git tags are the source of truth for released versions.
Do not update a version file or ask GoReleaser to calculate the next version.

> [!WARNING]
> The Go rewrite is still stabilizing throughout the `v0.x.y` series and is not yet considered stable for production.
> Test migration from the Python controller before deploying a release.
> Stop the Python controller before starting the Go controller.
> Roll back only when no managed object is actively deleting.
> The Go controller remains responsible for recovery after deletion starts.

## Version tags

Release tags must use Semantic Versioning that is valid for OCI:

```text
vMAJOR.MINOR.PATCH[-PRERELEASE]
```

For example, `v0.2.0` and `v0.2.0-rc.1` are valid.
Build metadata such as `v0.2.0+build.1` is not allowed because `+` is not valid in an OCI image tag.
Never move or reuse a published tag.

A tag maps to the artifacts as follows:

| Artifact | Version for tag `v0.2.0` |
|---|---|
| GitHub Release | `v0.2.0` |
| OCI image | `quay.io/azimuth/capi-janitor-openstack-go:v0.2.0` |
| Helm chart | chart version `0.2.0`, app version `v0.2.0` |
| Binary archives | `capi-janitor-openstack-go_v0.2.0_linux_<arch>.tar.gz` |
| Kubernetes bundle | `install.yaml`, referencing the `v0.2.0` OCI image |

The image workflow publishes a short commit SHA tag for every build.
Branch builds also publish branch tags, but they do not create GitHub Releases.
For PR and main builds, the chart version is `<base>-dev.<run-id>.<attempt>` and the app version is the short commit SHA.
Here, `<base>` is the SemVer action's version without prerelease or build metadata.
The run ID and attempt come from `GITHUB_RUN_ID` and `GITHUB_RUN_ATTEMPT`.
A PR or main build of a tagged commit still receives a development version, so it does not overwrite the released chart.
Development charts are excluded from Artifact Hub, including builds made after an RC tag.

## What builds each artifact

- The shared `azimuth-cloud/github-actions/docker-multiarch-build-push` action builds and publishes the OCI image from the Dockerfile for `linux/amd64` and `linux/arm64`.
  The Makefile supplies the Go builder version from `go.mod`.
- Native `amd64` and `arm64` runners pull the published image by its short commit SHA tag.
  They smoke-test both manager entry points with the chart's non-root and read-only filesystem settings.
  Each runner also generates a CycloneDX SBOM retained as an Actions artifact.
- Helm publication starts after the shared image action, manifest verification, and native image checks succeed.
  The OCI publisher packages, publishes and signs the chart, then the workflow publishes the Artifact Hub repository metadata.
- GoReleaser builds the Linux `amd64` and `arm64` `manager` binaries and archives them with the README and license.
  It creates SHA-256 checksums and attaches the archives and standalone Kubernetes bundle to the GitHub Release.

The Docker image and GoReleaser archives are separate builds from the same tagged commit.
They are not expected to contain identical binaries.

## Helm chart distribution

The chart is published to `oci://quay.io/azimuth/cluster-api-janitor-openstack-charts/cluster-api-janitor-openstack`.
New controller images are published to `quay.io/azimuth/capi-janitor-openstack-go`.
Existing GHCR image tags and published releases remain unchanged; this change applies to new publications.
Charts are no longer published to GitHub Pages.

The existing Artifact Hub registration is recorded in [`chart/artifacthub-repo.yaml`](../chart/artifacthub-repo.yaml).
Artifact Hub indexes the chart and repository metadata from Quay.
No manual upload or Artifact Hub token is needed.

### Publication setup

Configure `QUAY_IO_USER` and `QUAY_IO_TOKEN` as both Actions and Dependabot secrets.
Grant that account write access to both the `azimuth/capi-janitor-openstack-go` image repository and the `azimuth/cluster-api-janitor-openstack-charts` chart repository on Quay.
Keep the existing `OS_CLOUDS` secret in both stores for cloud tests.
The reusable publication workflow inherits the caller's secrets.
The Helm publisher signs and verifies charts with Cosign, using `id-token: write` for keyless signing.
Image publication authenticates to Quay with the same credentials.

Both Quay repositories must be public so CI and deployments can pull charts and images anonymously.
Before running cloud integration tests or publishing a release, verify access without registry credentials.
Use an already published chart version without the release tag's leading `v`, and confirm that its app version identifies the expected image:

```sh
helm show chart \
  oci://quay.io/azimuth/cluster-api-janitor-openstack-charts/cluster-api-janitor-openstack \
  --version <version>
```

Also verify that `quay.io/azimuth/capi-janitor-openstack-go:<app-version>` can be pulled without credentials.

## Image vulnerability checks

The [Azimuth shared image-build action](https://github.com/azimuth-cloud/github-actions/blob/master/docker-multiarch-build-push/action.yml) owns Grype reporting, the vulnerability gate, SARIF upload, and image signing.
The [Python Janitor](https://github.com/azimuth-cloud/cluster-api-janitor-openstack/blob/main/.github/workflows/build-push-artifacts.yaml) and [Addon Provider](https://github.com/azimuth-cloud/cluster-api-addon-provider/blob/main/.github/workflows/build-push-artifacts.yaml) use the same action, so scanner versions and reporting behavior are maintained centrally.

Grype scans the published multi-architecture reference with the shared action's defaults.
This does not establish separate vulnerability results for every architecture.
The native smoke tests and per-architecture CycloneDX SBOM artifacts are separate checks.
The shared action uploads SARIF results to GitHub Code Scanning.
The calling workflow and image job grant `security-events: write` for those uploads and `id-token: write` for keyless image signing.

The vulnerability gate fails on Critical vulnerabilities with an available fix.
Lower severity findings and vulnerabilities without a fix remain visible in the report.
Scanner, SARIF upload, and signing failures also stop the image job and prevent the downstream Helm chart and GitHub Release from publishing.
The shared action pushes the image before scanning and signing it, so a failure at those later steps can leave the image published.

## Before tagging

1. For the first Python replacement release, confirm the [replacement work list](../ROADMAP.md#replacement-release-work), including a passing [Azimuth integration run and migration check](integration-testing.md).
2. Confirm CI is green, including the `GoReleaser snapshot` job.
   This job builds archives, checksums, and the Kubernetes bundle without publishing anything.
3. Review the proposed tag and release notes.
4. Create and push the tag from the intended commit:

   ```sh
   git tag -a v0.2.0 -m "v0.2.0"
   git push origin v0.2.0
   ```

## Publication order

The tag workflow deliberately publishes in this order:

1. Build and push the multi-architecture image through the shared action, run its vulnerability reporting and gate, sign the image, and verify the manifest contains both supported architectures.
2. Run the native image checks and retain their CycloneDX SBOMs as Actions artifacts.
3. Package, publish and sign the Helm chart, then publish the Artifact Hub repository metadata.
4. Build the binary archives and Kubernetes bundle and upload them to a draft GitHub Release.
5. Make the GitHub Release public only after every preceding step succeeds.

Uploads are separate operations, so a later failure does not remove images, charts or metadata already published.
If an image or chart job fails, no GitHub Release is created.
If GoReleaser fails after creating its draft, the draft remains private and can be reused by a rerun.
Fix the failure and rerun the failed job.
Keep the published tag unchanged when retrying.

## Local snapshot

With GoReleaser v2 installed, the same packaging validation can be run locally:

```sh
goreleaser release --snapshot --clean
```

Snapshot artifacts are written to `.release/dist/`.
The generated release bundle is staged at `.release/install.yaml`.
The `.release/` directory is not committed.
