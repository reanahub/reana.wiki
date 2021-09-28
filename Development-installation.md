To work with REANA cluster source code, we recommend that you follow the guide below:

**1.** Install the cluster dependencies: 

- [Docker](https://docs.docker.com/engine/install/)
- [Kind](https://kind.sigs.k8s.io/docs/user/quick-start/)
- [Kubectl](https://kubernetes.io/docs/tasks/tools/install-kubectl/)
- [Helm](https://helm.sh/docs/intro/install/)

**2.** Install the development environment

- [pyenv](https://github.com/pyenv/pyenv#installation)
- [pyenv-virtualenv](https://github.com/pyenv/pyenv-virtualenv#installation)
- [pyenv-virtualenvwrapper](https://github.com/pyenv/pyenv-virtualenvwrapper#installation)

*Tip:* If you are a macOS user, we recommend installing via Homebrew.

**3.** Find what Python version is currently used for development
by checking the base image Python version in the `Dockerfile` of one of the REANA cluster components
(e.g. [REANA server Dockerfile](https://github.com/reanahub/reana-server/blob/master/Dockerfile)).
Set up a virtual environment with the proper Python version
and install the `reana-dev` helper script:

```console
$ mkdir ~/reanahub && cd ~/reanahub # or choose directory that suits you
$ mkvirtualenv -p python3.8 reana
$ workon reana
(reana) $ pip install git+git://github.com/reanahub/reana.git#egg=reana
```

**4.** Fork and clone all REANA source code repositories:

```console
(reana) $ reana-dev git-fork -c CLUSTER # fork all listed repositories 
(reana) $ reana-dev git-clone -c CLUSTER -u johndoe
```

You can customize the browser by adding the `-b` flag, e.g. **macOS** users can run:

```console
(reana) $ eval "$(reana-dev git-fork -c ALL -b open)"
```

**5.** Create a new REANA cluster:

```console
(reana) $ reana-dev cluster-create
```

**6.** Build all components:

```console
(reana) $ reana-dev cluster-build
```

**7.** Deploy REANA:

```console
(reana) $ reana-dev cluster-deploy \
            --admin-email john.doe@example.org \
            --admin-password mysecretpassword
```

**8.** Run an example by using helper script:

```console
(reana) $ reana-dev run-example -c reana-demo-helloworld
```

or use `reana-client`. For this, check [First Example](https://docs.reana.io/getting-started/first-example/) page.