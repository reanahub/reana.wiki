## Contents

1. <a href="#About">About</a>
2. <a href="#How-to-work-with-workflow-complexity-outside-of-REANA-cluster">How to work with workflow complexity outside of REANA cluster</a>

## About

Workflow complexity is an internal concept we use in REANA in order to help
decide which workflow to schedule. It expressed how many jobs the workflow
would like to start, and how many memory each individual job would consume.

The workflow complexity value looks symbolically as follows `[(4, 4G), (3,
2G)]` meaning that when the given workflow starts, it would like to launch 4
jobs of 4 GB RAM each, and 3 jobs of 2GB RAM each.

The workflow complexity numbers for given workflow can be obtained by parsing
the workflow DAG specification and studying how many jobs will be started in
parallel upon launch and how many `kubernetes_memory_limit` each job asks for.

## How to work with workflow complexity outside of REANA cluster

Despite the fact that the workflow complexity logic belongs to `reana-server`,
it can be tested without the cluster running by importing the appropriate
functions from a python shell:

```console
$ mkvirtualenv foo
$ pip install ../reana-client ../reana-server ipython
$ cd ../reana-demo-root6-roofit
$ ipython
```

and then in the Python REPL:

```python
In [1]: from reana_client.utils import load_reana_spec

In [2]: from reana_server.complexity import estimate_complexity

In [3]: reana_yaml = load_reana_spec('./reana.yaml')
==> Verifying REANA specification file... ./reana.yaml
  -> SUCCESS: Valid REANA specification file.
==> Verifying REANA specification parameters...
  -> SUCCESS: REANA specification parameters appear valid.
==> Verifying workflow parameters and commands...
  -> SUCCESS: Workflow parameters and commands appear valid.
==> Verifying dangerous workflow operations...
  -> SUCCESS: Workflow operations appear valid.

In [4]: from reana_server import complexity as reana_server_complexity

In [5]: reana_server_complexity.REANA_COMPLEXITY_JOBS_MEMORY_LIMIT = '4Gi'

In [6]: estimate_complexity('serial', reana_yaml)
Out[6]: [(1, 4294967296.0)]
```
