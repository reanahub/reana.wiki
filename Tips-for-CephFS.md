This page summarizes the local Rook CephFS workflow used to test REANA against
a real CSI-backed `ReadWriteMany` filesystem on Kind. The focus is local
development and storage-behavior validation, not production deployment.

## What this setup gives you

- a local `rook-cephfs` storage class backed by Rook
- a REANA deployment that uses CephFS for `shared_storage`
- a separate infrastructure storage path so that database and RabbitMQ storage
  are kept separate from user runtime workspaces
- a validated variant where both `shared_storage` and
  `infrastructure_storage` are separate PVCs from the same `rook-cephfs`
  storage class
- a repeatable smoke path for `fsGroup` and shared-workspace validation

## Assumptions

- you already have a running single-node Kind cluster
- `kubectl`, `kind`, `docker`, and `helm` are installed
- you are running the commands below from the root of the `reana` repository

## 1. Check whether the current cluster underlay can host Ceph OSDs

Rook needs raw block devices for Ceph OSDs. The default Kind storage class is
usually `rancher.io/local-path`, which does not support raw block PVCs.

```console
$ scripts/check-cephfs-dev-prereqs.sh standard
```

If this fails on a default local Kind setup, this is expected. The workaround is
to attach loop-backed raw devices directly inside the Kind node container.

## 2. Attach loop-backed raw devices to the Kind node

The helper below provisions loop devices inside `kind-control-plane`:

```console
$ scripts/setup-kind-rook-loop-devices.sh kind-control-plane
```

Useful overrides:

```console
$ DEVICE_COUNT=3 DEVICE_SIZE=6G \
  scripts/setup-kind-rook-loop-devices.sh kind-control-plane
```

The helper creates loop-backed image files under `/var/lib/rook-dev` inside the
Kind node and synthesizes the udev metadata Rook expects.

## 3. Deploy Rook CephFS

```console
$ scripts/deploy-kind-rook-cephfs.sh
```

This deploys:

- the Rook operator
- a local Ceph cluster
- the `reanafs` Ceph filesystem
- the `rook-cephfs` storage class

Useful readiness checks:

```console
$ kubectl -n rook-ceph get cephcluster rook-ceph -o wide
$ kubectl -n rook-ceph get cephfilesystem reanafs -o wide
$ kubectl get storageclass rook-cephfs
```

## 4. Smoke-test the `rook-cephfs` storage class

The checked-in smoke PVC and pod are enough to verify RWX provisioning:

```console
$ kubectl apply -f etc/rook-cephfs-kind/test-pvc.yaml
$ kubectl apply -f etc/rook-cephfs-kind/test-pod.yaml
$ kubectl logs rook-cephfs-smoke
```

Expected output includes the contents of `probe.txt`, proving the PVC is
mounted and writable.

Cleanup:

```console
$ kubectl delete pod rook-cephfs-smoke --ignore-not-found
$ kubectl delete pvc rook-cephfs-smoke --ignore-not-found
```

## 5. Deploy REANA with separate runtime and infrastructure storage

### Validated local split

The local validation that was actually exercised used:

- CephFS for `shared_storage`
- a separate hostPath root for `infrastructure_storage`

This keeps infrastructure storage separate from user runtime workspaces while
keeping local iteration simple.

The checked-in development profile is `helm/configurations/values-dev-cephfs.yaml`.

The relevant storage part is:

```yaml
shared_storage:
  backend: cephfs
  volume_size: 200
  access_modes: ReadWriteMany
  fs_group: 0
  storage_class_name: rook-cephfs

infrastructure_storage:
  backend: hostpath
  hostpath:
    root_path: /var/reana-infrastructure
```

Because the infrastructure storage is a hostPath, create the database and
RabbitMQ directories inside the Kind node first:

```console
$ docker exec kind-control-plane mkdir -p \
  /var/reana-infrastructure/db \
  /var/reana-infrastructure/rabbitmq/mnesia
```

Then deploy REANA:

```console
$ reana-dev cluster-deploy \
  -v helm/configurations/values-dev-cephfs.yaml \
  --admin-email john.doe@example.org \
  --admin-password mysecretpassword
```

If you are validating unreleased storage or security-context changes, make sure
that `reana-workflow-controller` and `reana-job-controller` images actually
contain the code under test. Otherwise the CephFS run will exercise an older
runtime pod-generation path and the result will be misleading.

### Closer-to-recommendation split

To emulate the storage-volume recommendations more closely, REANA can use two
separate PVCs backed by the same Rook CephFS storage class:

```yaml
infrastructure_storage:
  backend: cephfs
  volume_size: 10
  access_modes: ReadWriteMany
  storage_class_name: rook-cephfs

shared_storage:
  backend: cephfs
  volume_size: 200
  access_modes: ReadWriteMany
  fs_group: 0
  fs_group_change_policy: OnRootMismatch
  storage_class_name: rook-cephfs
```

This variant was validated locally on Kind + Rook CephFS. It resulted in two
distinct bound PVCs, one for infrastructure pods and one for user runtime
workspaces:

- `ceph2vol-infrastructure-persistent-volume`
- `ceph2vol-shared-persistent-volume`

This relies on chart support for `infrastructure_storage.storage_class_name`
in the same way as `shared_storage.storage_class_name`.

The infrastructure pods mounted the infrastructure PVC, while the
`reana-run-batch` and `reana-run-job` pods mounted the shared PVC. Runtime
containers still ran as `uid=1000 gid=0`, and files created in workflow
workspaces were owned `1000:0` as expected.

One caveat when testing multiple REANA releases side by side on the same Kind
cluster: REANA truncates the release prefix to 13 characters. Use a short,
unique release name, or set `fullnameOverride`, otherwise cluster-scoped
resources such as the CVMFS storage class may collide between releases.

## 6. `fsGroup` combinations worth exercising on CephFS

The following storage settings were useful for local validation:

True chart-default asymmetry:

```yaml
shared_storage:
  backend: cephfs
  fs_group: ""
  fs_group_change_policy: OnRootMismatch
  storage_class_name: rook-cephfs
```

Explicitly aligned group:

```yaml
shared_storage:
  backend: cephfs
  fs_group: 0
  fs_group_change_policy: OnRootMismatch
  storage_class_name: rook-cephfs
```

Fallback policy:

```yaml
shared_storage:
  backend: cephfs
  fs_group: 0
  fs_group_change_policy: Always
  storage_class_name: rook-cephfs
```

## 7. Run the shared-storage smoke

Once REANA is up, use the checked-in non-root smoke workflow:

```console
$ scripts/check-shared-storage-fsgroup-smoke.sh
```

This runs the same workflow twice against the same workspace and verifies that:

- the first run can create files
- the second run can reuse the existing workspace
- the second run can read and append to files created by the first run

For the Jupyter path, use:

```console
$ scripts/check-jupyter-session-nonroot-smoke.sh
```

## 8. Cleanup

Remove the Rook resources:

```console
$ scripts/undeploy-kind-rook-cephfs.sh
```

Remove the loop-backed devices from the Kind node:

```console
$ scripts/cleanup-kind-rook-loop-devices.sh kind-control-plane
```

If you also want to reset the REANA deployment, remove it separately using the
usual `reana-dev` or `helm uninstall` workflow for your local stack.
