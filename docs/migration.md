# Migrating from Python to Go

The Go controller recognizes the Python finalizer `janitor.capi.stackhpc.com` and can adopt existing `OpenStackCluster` objects.
Use the existing Helm release and namespace; the examples use `cluster-api-janitor-openstack` in `capi-janitor-system`.
You need Helm 3.8 or later, `kubectl` and `jq`.

## Before the handover

- Let current cluster deletions finish under Python, then prevent new deletion requests until the handover is complete.
- Verify the [identity and cleanup contract](design/python-compatibility-policy.md): a same-namespace direct Secret, explicit `v3applicationcredential`, and an effective cluster name matching OCCM and Cinder CSI ownership fields.
- Review volume and credential policies, image overrides, custom CAs, resources and scheduling values.
  Changing the controller does not opt a Secret into credential deletion.
- Record the existing Helm revision, controller image, and the finalizer and owned resource IDs of a disposable cluster created under Python.
  Keep credentials available until their owning cleanup workflow has finished.

Do not run Python and Go against the same objects at the same time.

## Prepare the chart and values

Download the new chart before stopping Python.
Use a published chart version without the release tag's leading `v`:

```sh
JANITOR_RELEASE=cluster-api-janitor-openstack
JANITOR_NAMESPACE=capi-janitor-system
JANITOR_VERSION=0.1.1
JANITOR_WORKDIR=$(mktemp -d)

helm pull \
  oci://quay.io/azimuth/cluster-api-janitor-openstack-charts/cluster-api-janitor-openstack \
  --version "$JANITOR_VERSION" \
  --destination "$JANITOR_WORKDIR"

helm history "$JANITOR_RELEASE" --namespace "$JANITOR_NAMESPACE"
helm get values "$JANITOR_RELEASE" --namespace "$JANITOR_NAMESPACE" -o json \
  > "$JANITOR_WORKDIR/previous-values.json"
jq '(. // {}) | del(.image.repository, .image.tag)' \
  "$JANITOR_WORKDIR/previous-values.json" > "$JANITOR_WORKDIR/go-values.json"
```

Review `go-values.json`: it preserves user values but removes the Python image override so the Go chart selects its release image.
If you use a mirror, set the matching Go image explicitly.
Keep the saved values private and remove the working directory after migration.

## Stop Python and upgrade the existing release

Check the Python Deployment name and image, then scale it down:

```sh
kubectl get deployment "$JANITOR_RELEASE" --namespace "$JANITOR_NAMESPACE" \
  -o jsonpath='{.spec.template.spec.containers[*].image}{"\n"}'
kubectl scale deployment "$JANITOR_RELEASE" --namespace "$JANITOR_NAMESPACE" --replicas=0
kubectl get pods --namespace "$JANITOR_NAMESPACE" \
  --selector="app.kubernetes.io/instance=$JANITOR_RELEASE"
```

Wait until all of the Python Deployment's Pods have terminated.
Check that no other Python Janitor installation is running in the management cluster and that no `OpenStackCluster` deletion has started during the handover.
Upgrade the existing release:

```sh
helm upgrade "$JANITOR_RELEASE" \
  "$JANITOR_WORKDIR/cluster-api-janitor-openstack-$JANITOR_VERSION.tgz" \
  --namespace "$JANITOR_NAMESPACE" \
  --reset-values \
  --values "$JANITOR_WORKDIR/go-values.json" \
  --wait --timeout 10m
```

Do not use `--atomic` or automatic rollback for this transition: a failed upgrade could otherwise restart Python after Go has begun cleanup.
Confirm the Go image, Deployment readiness and absence of authentication or reconciliation errors before accepting new deletion requests.
Do not rename or manually remove the existing finalizer during migration.

## Validate cleanup

After switching to Go, request normal deletion of the disposable cluster and verify:

1. Go completes the expected cleanup and removes its finalizer.
2. Independent reads confirm the recorded resources selected for deletion are absent.
   Only an exact-resource `404` proves absence; authentication and endpoint failures do not.
3. Resources outside the [ownership rules](design/resource-ownership-matrix.md), including those protected by policy, remain present.
4. Other workload clusters retain their identity, configuration and health.

CAPO deletes infrastructure such as servers; OCCM and CSI may delete resources when their Services or PVCs are removed independently.
In an Azimuth environment, the scheduling operator can delete leased credentials after Janitor finishes when the Janitor credential policy is `keep`.

The [integration guide](integration-testing.md) describes how to test cleanup with resources owned only by Janitor.

## Recovery

If the upgrade fails, inspect Helm status and Go logs, fix the Go installation and retry with Python stopped.
After deletion or a Go credential checkpoint starts, use Go for recovery.
Retain the referenced Secret and application credential, and do not force-remove finalizers to bypass failed cleanup.

Returning to Python needs an explicit review showing that no managed object is deleting and no Go cleanup or credential transition is in progress.
The [credential checkpoint contract](design/python-compatibility-policy.md#application-credential-cleanup) describes recovery boundaries and cases requiring manual investigation.
