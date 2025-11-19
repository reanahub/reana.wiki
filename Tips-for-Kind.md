## Contents

1. <a href="#Pause-kind-when-not-needed">Pause Kind when not needed</a>
2. <a href="#Install-metrics-server-locally">Instal metrics-server locally</a>

## Pause Kind when not needed

When you know you are not going to 't work with REANA locally for several
hours, you can pause Kind docker process by doing:

```console
$ reana-dev cluster-pause
```

This will issue `docker pause kind-control-plane` command internally. Pausing
Kind in this manner will help to save some battery life (and some fan noise!).

When you are ready to work on REANA again, you can run:

```console
$ reana-dev cluster-unpause
```

It may take a few minutes before all the networking between the pods is up and
running and the cluster is operational again.

(Note that "unpausing" was sometime causing issues in the past when sleeping
for long, moving between countries and wifi networks, and updating operating
systems and kernels in the meantime, and whatnot. If it happens that the
cluster doesn't wake up, `kind delete cluster` might be a handy last resort.)

## Install metrics-server locally

If `kubectl top nodes` doesn't work for you locally on Kind, it is because you
need  Kubernetes `metrics-server` installed.  Please follow these steps:

## Install cluster with worker nodes

If you would like to launch the kind cluster with worker nodes to have a more realistic production scenario, you can specify the `--worker-nodes` flag. By this approach, you have not only the control plane but also some worker nodes inside yourlocal kind cluster.
 
An example command to create the cluster with 3 worker nodes could be 
```console
$ reana-dev cluster-create -m /var/reana:/var/reana --mode debug --worker-nodes 3
```
 
You can check that the cluster is indeed created with worker nodes by `kubectl get nodes`.
```console
$ kubectl get nodes
NAME                 STATUS   ROLES           AGE     VERSION
kind-control-plane   Ready    control-plane   4m30s   v1.30.0
kind-worker          Ready    <none>          4m7s    v1.30.0
kind-worker2         Ready    <none>          4m8s    v1.30.0
kind-worker3         Ready    <none>          4m9s    v1.30.0
```

```console
$ kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
$ kubectl edit -n kube-system deployment/metrics-server
# Add `--kubelet-insecure-tls` to `spec.template.spec.containers[0].args` and save.
```

## Backing up REANA data
Here are the two ways to back up REANA on a local kind deployment:

1. Back up the REANA PostgreSQL database. This will back up the database (workflow history, metadata, etc.) but not the workflow workspaces or generated files. Firstly, find the DB pod: `kubectl get pods | grep db`. Exec into it and dump the DB:
```
kubectl exec <db-pod> -- \
  sh -c 'pg_dump -U reana > /tmp/reana_backup.dump'
``` 
Then copy it to your machine:
```
kubectl cp <db-pod>:/tmp/reana_backup.dump ./reana_backup.dump
```
To restore on a new install, copy the file back into the DB pod and run `pg_restore`.

2. Copy from the kind node. If you'd like to backup the full REANA instance with DB and workspaces, this grabs the raw workflow files exactly as they exist inside the cluster. The workflow files live under: `/var/reana`. This will back up everything, including the database, users, messages.
```
docker cp kind-control-plane:/var/reana ./reana_workspaces_backup
```
You can copy them back into a new cluster later if needed.
