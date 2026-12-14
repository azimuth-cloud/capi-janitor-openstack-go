# Releasing and versioning

Push a tag to run the [artifact workflow](../.github/workflows/build-push-artifacts.yaml).
The tag sets the image, chart, binary and installation bundle versions; no version-file edit is needed.

> [!WARNING]
> The `v0.x.y` series is still stabilizing and is not considered production-stable.
> Validate releases in your environment and follow the [Python migration guidance](migration.md) before replacing an existing controller.

## Version tags

Release tags must use Semantic Versioning that is valid for OCI:

```text
vMAJOR.MINOR.PATCH[-PRERELEASE]
```

Build metadata (`+...`) is not allowed in OCI image tags.
Never move or reuse a published tag.

A tag maps to the artifacts as follows:

| Artifact | Version for tag `v0.2.0` |
|---|---|
| GitHub Release | `v0.2.0` |
| OCI image | `quay.io/azimuth/capi-janitor-openstack-go:v0.2.0` |
| Helm chart | chart version `0.2.0`, app version `v0.2.0` |
| Binary archives | `capi-janitor-openstack-go_v0.2.0_linux_<arch>.tar.gz` |
| Kubernetes bundle | `install.yaml`, referencing the `v0.2.0` OCI image |

Every image has a short commit SHA tag; branch builds also publish a branch tag and release builds publish a release tag.
Only release-tag builds create GitHub Releases.
For PR and main builds, the chart version is `<base>-dev.<run-id>.<attempt>` and the app version is the short commit SHA.
Here, `<base>` is the SemVer action's version without prerelease or build metadata.
`<run-id>` and `<attempt>` come from `GITHUB_RUN_ID` and `GITHUB_RUN_ATTEMPT`.
A PR or main build of a tagged commit still receives a development version, so it does not overwrite the released chart.
Development charts are excluded from Artifact Hub.

## Helm chart distribution

The chart is published to `oci://quay.io/azimuth/cluster-api-janitor-openstack-charts/cluster-api-janitor-openstack`.
New controller images are published to `quay.io/azimuth/capi-janitor-openstack-go`.
Historical releases may still reference GHCR images.
Retain those images while their releases or rollback paths are in use.
GitHub Pages is no longer used for chart publication.

Artifact Hub indexes the Quay chart using the registration in [`chart/artifacthub-repo.yaml`](../chart/artifacthub-repo.yaml).

### Publication setup

Configure `QUAY_IO_USER` and `QUAY_IO_TOKEN` as both Actions and Dependabot secrets.
Grant that account write access to both the `azimuth/capi-janitor-openstack-go` image repository and the `azimuth/cluster-api-janitor-openstack-charts` chart repository on Quay.
Keep the existing `OS_CLOUDS` secret in both stores for cloud tests.
The reusable publication workflow inherits the caller's secrets.
Ensure the Action revisions used by the workflow are allowed by the organisation's Actions policy.
Dependabot's dependency-name allow list does not approve individual Action versions or SHAs.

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

The [Azimuth shared image-build action](https://github.com/azimuth-cloud/github-actions/blob/master/docker-multiarch-build-push/action.yml) runs Grype, uploads SARIF results and signs images.

Grype scans the published multi-architecture reference with the shared action's defaults.
This does not establish separate vulnerability results for every architecture.
The native smoke tests and per-architecture CycloneDX SBOM artifacts are separate checks.
SARIF upload requires `security-events: write`; keyless image and chart signing requires `id-token: write`.

The vulnerability gate fails on Critical vulnerabilities with an available fix.
Lower severity findings and vulnerabilities without a fix remain visible in the report.
Scanner, SARIF upload, and signing failures also stop the image job and prevent the downstream Helm chart and GitHub Release from publishing.

## Before tagging

1. Review the changes against the [compatibility policy](design/python-compatibility-policy.md) and confirm the relevant [integration and migration validation](integration-testing.md#validation-evidence).
2. Confirm CI is green, including the `GoReleaser snapshot` job.
3. Review the proposed tag and release notes, including any changed cleanup behaviour or migration requirements.
4. Create and push the tag from the intended commit:

   ```sh
   git tag -a v0.2.0 -m "v0.2.0"
   git push origin v0.2.0
   ```

## Publication order

The tag workflow runs these steps:

1. Build the Dockerfile for `linux/amd64` and `linux/arm64` through the shared action, using the Go version from `go.mod`.
   Push the image, scan and sign it, and verify both architectures in its manifest.
2. Pull the image anonymously on native runners and smoke-test both manager entry points with non-root, read-only filesystem settings.
   Generate a CycloneDX SBOM for each architecture and retain it as an Actions artifact.
3. Package, publish and sign the Helm chart, then publish the Artifact Hub repository metadata to Quay.
4. Use GoReleaser to build Linux `amd64` and `arm64` binary archives, SHA-256 checksums and the standalone Kubernetes bundle.
   Upload the files to a draft GitHub Release.
5. Make the GitHub Release public only after every preceding step succeeds.

The container image and binary archives are built separately from the same tagged commit.

Let the workflow upload all assets to its draft before publishing it.
[Immutable releases](https://docs.github.com/en/code-security/concepts/supply-chain-security/immutable-releases) lock the tag and assets at publication; missing files require a new release tag.

Images are pushed before scanning and signing, so failures can leave published images, charts or metadata behind.
A GitHub Release is created only after image and chart jobs succeed.
If GoReleaser leaves a draft, fix the failed job and rerun it to reuse the draft.
Keep the tag unchanged when retrying.

## Local snapshot

Use the GoReleaser version pinned in [CI](../.github/workflows/ci.yml) to check packaging locally:

```sh
goreleaser release --snapshot --clean
```

Snapshot artifacts are written to `.release/dist/`.
The generated release bundle is staged at `.release/install.yaml`.
