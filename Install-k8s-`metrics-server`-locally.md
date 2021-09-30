#### Install Kubernetes `metrics-server` locally
If `kubectl top nodes` doesn't work for you, it's because you need  `metrics-server` installed.

```console
$ kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
$ kubectl edit -n kube-system deployment/metrics-server
# Add `--kubelet-insecure-tls` to `spec.template.spec.containers[0].args` and save.
```
