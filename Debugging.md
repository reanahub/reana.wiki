## Contents

1. <a href="#Using-wdb">Using wdb</a>

## Using wdb

This page provides example how to debug REANA cluster component internally,
e.g. see the incoming API requests coming through micro services, thanks to
[wdb](https://github.com/Kozea/wdb).

**1.** The REANA cluster should be created in the debugging mode, which allows
for live code mounting and live code reloads:

```console
$ reana-dev cluster-create --mode=debug
```

**2.** The REANA cluster components that you would like to debug should be
build also in debugging mode. It could be one component only, or the full
cluster:

```console
$ reana-dev docker-build -b DEBUG=1 -c reana-server
$ reana-dev kind-load-docker-image -c reana-server
```

**3.** Deploy the cluster:

```console
$ reana-dev cluster-deploy --admin-email john.doe@example.org --admin-password mysecretpassword --mode debug
```

**4.** Add a breakpoint (using [wdb](https://github.com/Kozea/wdb)) for example
in the [list workflows
endpoint](https://github.com/reanahub/reana-server/blob/94421a4cf4effb8370ec7eaabfa03a72d2edb53f/reana_server/rest/workflows.py#L197):

```diff
    """
+   import wdb; wdb.set_trace()
    try:
```

**5.** Call `reana-client list` from the command line:

```console
$ reana-client list
```

**6.** Open the debugging session in your web browser:

```console
$ firefox http://localhost:31984
```

![Debugging](https://user-images.githubusercontent.com/4990025/104210174-d98e1f00-5432-11eb-9aa0-1d4447c79fa4.png)
