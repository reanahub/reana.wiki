To work with REANA cluster source code, we recommend that you follow the guide below:

**1.** Find what Python version is currently used for development
by checking the base image Python version in the `Dockerfile` of one of the REANA cluster components
(e.g. [REANA server Dockerfile](https://github.com/reanahub/reana-server/blob/master/Dockerfile)).
Set up a virtual environment with the proper Python version
and install the `reana-dev` helper script:

```console
$ mkdir ~/src && cd ~/src
$ virtualenv ~/.virtualenvs/reana
$ source ~/.virtualenvs/reana/bin/activate
(reana) $ pip install git+git://github.com/reanahub/reana.git#egg=reana
```

**2.** Fork and clone all REANA source code repositories:

```console
(reana) $ reana-dev git-fork --help
(reana) $ eval "$(reana-dev git-fork -c ALL)"
(reana) $ reana-dev git-clone -c ALL -u johndoe
```

You can customize the browser by adding the `-b` flag, e.g. **macOS** users can run:

```console
(reana) $ eval "$(reana-dev git-fork -c ALL -b open)"
```

**3.** Create a new REANA cluster:

```console
(reana) $ reana-dev cluster-create
```

**4.** Build all components:

```console
(reana) $ reana-dev cluster-build
```

**5.** Deploy REANA:

```console
(reana) $ reana-dev cluster-deploy \
            --admin-email john.doe@example.org \
            --admin-password mysecretpassword
```

**6.** Run an example by using helper script:

```console
(reana) $ reana-dev run-example -c reana-demo-helloworld
```

or use `reana-client`. For this, check [First Example](https://docs.reana.io/getting-started/first-example/) page.