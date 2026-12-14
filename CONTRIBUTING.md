# Contributing

Contributions and suggestions are welcome.
Check existing issues and PRs before opening a new one.

## Making a contribution

Fork PRs run the ordinary CI checks.
Artifact publication and cloud integration tests require credentials and run only for PRs from the organisation's repository.

To request full integration testing, open a PR against a feature branch in that repository.
A maintainer can review and merge it into that branch, then open an internal PR to the default branch to run the integration tests.

Dependabot PRs run the same integration tests as other internal PRs when relevant files change.
Configure the required Dependabot secrets as described in [Publication setup](docs/releasing.md#publication-setup).

### Helm template snapshots

CI uses the Helm [unittest](https://github.com/helm-unittest/helm-unittest) plugin to check for changes to rendered manifests.
If you change chart templates or values, update the saved snapshots from the repository root:

```
docker run -i --rm -v $(pwd):/apps helmunittest/helm-unittest chart -u
```

The `-u` option updates the existing snapshots.
