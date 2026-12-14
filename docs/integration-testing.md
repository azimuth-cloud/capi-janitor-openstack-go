# OpenStack integration tests

The [Integration tests workflow](../.github/workflows/test-pr.yaml) deploys a candidate Go chart into an Azimuth test environment and runs its normal Kubernetes cluster tests plus a Janitor acceptance test.
The [suite template](../test/integration/janitor_suite.robot) extends Azimuth's Robot Framework tests.
Its Python helpers run outside the Go controller image.
See the [development guide](development.md) for unit tests and isolated API-server tests that do not need OpenStack.

## What the additional test checks

The test creates a unique namespace, a disposable application credential, and OpenStack resources with the existing OCCM and Cinder ownership fields.
It creates ownerless `OpenStackCluster` objects so CAPO does not provision or delete their infrastructure.
There are no workload Services or PVCs managing these fixtures, so OCCM and CSI cannot remove them during the test.

Three deletion rounds use the same fixtures, each with a new `OpenStackCluster` carrying the shared cleanup name in its cluster label.

| Round | Expected result |
| --- | --- |
| Foreign cluster LB tag, volume policy `keep`, credential annotation absent | Keep the LB, listener, pool, VIP FIP, volumes, snapshot, credential, and Secret. Delete the matching service security group |
| Malformed reserved LB tag, volume policy `keep`, credential policy `Delete` | Keep the protected resources and credential. Only the exact lowercase `delete` value opts into credential deletion |
| Same cluster LB tags and a second tagless LB, volume policy `delete`, credential policy `delete` | Delete both LBs and their listeners, pools, and VIP FIPs. Delete the owned snapshot and volume, retain the volume marked `keep=true`, then delete the test credential and Secret |

The `OpenStackCluster` objects omit API server load balancer fields to test cleanup without that CAPO status gate.
Each object starts paused with the existing finalizer `janitor.capi.stackhpc.com` already present, then deletion is requested and cleanup is unpaused.

The test waits for Janitor to finish, then immediately reads each recorded resource ID before fixture teardown starts.
Only an exact resource `404` means it is absent.
Authentication failures and other API errors fail the test.
Credential existence is checked with the independent CI credential, which remains valid after the test credential is deleted.
Fixture teardown removes remaining resources by their recorded test IDs and reports cleanup failures.

## Running in CI

The workflow runs on `pull_request` so it uses the workflow changes in that PR.
The workflow's path filter selects changes that need artifact publication and cloud tests.
These run only for same-repository PRs, including Dependabot PRs.
Fork PRs skip publication and cloud tests.
The Azimuth deployment pulls the published chart and controller image anonymously.
Complete the [Actions and Dependabot secret setup](releasing.md#publication-setup) before running the suite.

Changing a PR's base alone does not trigger this workflow.
Push a new commit or reopen the PR to start a fresh run against the new base.

The workflow uses the existing `OS_CLOUDS` secret and `TARGET_CLOUD` variable.
The selected credential must be able to create application credentials, as required by the Azimuth platform tests.
The disposable credential is unrestricted so it can delete itself, and expires after one day if cleanup is interrupted.

The cloud needs Octavia, Neutron, and Cinder, including LB tags and snapshots.
Allow quota for two LBs with listeners and pools, two floating IPs, two 1 GiB volumes, one snapshot, one security group, and a temporary network, subnet, and router.
Octavia may also consume provider resources such as Amphora instances.
If more than one external network is visible, set the repository variable `JANITOR_TEST_EXTERNAL_NETWORK_ID` to the test network ID.

The helpers use Azimuth's `bin/kube-connect` to reach the management cluster and stop the proxy during teardown.
Results appear in the existing Robot report and debug bundle artifacts.

To rerun only the Janitor case in an already provisioned, dedicated Azimuth CI environment, run from its azimuth-config checkout:

```sh
source ./ci.env
source ./bin/activate "$AZIMUTH_CONFIG_ENVIRONMENT" "$AZIMUTH_ENVIRONMENT"
export JANITOR_TEST_SOURCE=/absolute/path/to/capi-janitor-openstack-go
ansible-playbook azimuth_cloud.azimuth_ops.generate_tests -e @extra-vars.yml \
  -e "generate_tests_kubernetes_suite_template=$JANITOR_TEST_SOURCE/test/integration/janitor_suite.robot"
./bin/run-tests --include janitor
```

Run this only in the isolated CI environment; it creates and deletes real cloud resources.
If the runner is forcibly stopped before teardown finishes, use the fixture IDs in the Robot log to remove remaining test resources.
Do not use name prefixes to sweep the project.

## Offline checks

The helper checks run without OpenStack or Kubernetes access:

```sh
python3 -m venv .venv
source .venv/bin/activate
pip install -r test/integration/requirements.txt
python -m unittest discover -s test/integration -v
python -m unittest discover -s hack -p 'test_*workflow.py' -v
```

These checks cover fixture handling, assertions, cleanup guards and workflow configuration without cloud access.
Go unit tests and envtest cover checkpoint failures, restart recovery and API conflicts.

## Validation evidence

For each live validation, record the source commit, image and chart versions, CAPI and CAPO versions, workload Kubernetes version, cloud capabilities and results.

The inherited-finalizer fixture does not perform a Python-to-Go Helm upgrade; test the [handover](migration.md) separately and record both results.
Verify resource absence before teardown or fallback cleanup.
