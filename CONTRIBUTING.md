# Contributing

Contributions, bug reports and feedback are welcome.
Check the [open issues](https://github.com/azimuth-cloud/capi-janitor-openstack-go/issues) and pull requests before starting related work.

## Making a contribution

Open a pull request against `main`.
Describe the problem, the change and how you checked it.
For runtime or cleanup issues, include the relevant Janitor, CAPI and CAPO versions, logs and affected resource types.
Remove credentials and other sensitive values from reports and test fixtures.

See the [development guide](docs/development.md) for build and test commands.
Run checks appropriate to the change; documentation-only changes do not require a live OpenStack deployment.

For changes to cleanup behaviour:

- Explain which fields prove ownership and which resources must be preserved.
- Add matching and non-matching fixtures for changed selectors.
- Check partial failure, retry and restart behaviour where the change affects deletion or checkpoints.
- Follow the [compatibility policy](docs/design/python-compatibility-policy.md) and [resource ownership rules](docs/design/resource-ownership-matrix.md).

## Cloud integration tests

Fork PRs run ordinary CI without artifact publication or cloud credentials.
For cloud tests on a fork PR, a maintainer can copy the reviewed changes to a branch in this repository and open a PR.
The [integration suite](docs/integration-testing.md) uses the configured publication and cloud credentials to create and delete resources in a dedicated test environment.

## Helm template snapshots

CI uses [helm-unittest](https://github.com/helm-unittest/helm-unittest) snapshots to detect changes to rendered manifests.
After changing chart templates or values, update the affected snapshots from the repository root:

```sh
docker run -i --rm -v "$(pwd):/apps" helmunittest/helm-unittest chart -u
```

The `-u` option updates snapshots.
Review the diff and include the updated snapshots in the PR.
