## Contents

1. <a href="#About">About</a>
2. <a href="#Linux">Linux</a>
3. <a href="#macOS">macOS</a>
4. <a href="#Windows-using-wsl">Windows (Using WSL)</a>
5. <a href="#Next-steps">Next steps</a>

## About

In the [[Before you start]] you have explored REANA on your laptop from the
point of view of a researcher. In this page we'll set up the laptop for REANA
development. This will require to pay attention to certain things.

The REANA development is most comfortable on Linux and macOS systems.

## Linux

Linux runs containers natively and so is a very good choice for a REANA
development platform. Any Linux distribution should do. In experimental
particle physics, CentOS/Fedora/RHEL-based distributions are usually used in
production systems, and are also primary platforms for many HEP-specific
software packages such as [XRootD](https://xrootd.slac.stanford.edu/).
Consequently, Fedora might be a good Linux distribution choice. We shall use it
in the examples below.

At this point, you should have
[Docker](https://docs.docker.com/engine/install/),
[Kubectl](https://kubernetes.io/docs/tasks/tools/install-kubectl/),
[Kind](https://kind.sigs.k8s.io/docs/user/quick-start/), and
[Helm](https://helm.sh/docs/intro/install/) dependencies set up from the
[[Before you start]] times. If not:

```console
$ # install docker
$ sudo dnf -y install dnf-plugins-core
$ sudo dnf config-manager \
    --add-repo \
    https://download.docker.com/linux/fedora/docker-ce.repo
$ sudo dnf install docker-ce docker-ce-cli containerd.io
$ sudo systemctl enable --now docker
$ sudo usermod -aG docker $USER

$ # install kubectl
$ sudo dnf install kubernetes-client

$ # install kind (from release binaries)
$ curl -Lo ./kind https://kind.sigs.k8s.io/dl/v0.11.1/kind-linux-amd64
$ chmod +x ./kind
$ sudo mv ./kind /usr/local/bin

$ # install helm
$ sudo dnf install helm
```

The novel part in the REANA development is that we would like to be able to
comfortably test `reana-client` with any supported Python version that REANA
users can use, which is 3.8+ at this time. We can install them as follows:

```console
sudo dnf install python38 python39 python310 python311 python312
```

## macOS

macOS is another good choice for REANA development platform. Unlike Linux,
macOS doesn't run containers natively, and so a "transient" virtual machine is
necessary.

It is possible to use [Colima](https://github.com/abiosoft/colima) which also
provides an integrated lightweight Kubernetes environment using K3s as an
alternative to Kind. You could use Colima with Kind or with K3s.

Please don't forget to give sufficient memory to the virtual machine. At least
6 CPUs, 8 GB RAM, and 60 GB disk space is recommended. Here is an example how
to launch a Colima VM with K3s on a MacBook Pro with Apple Silicon:

```console
colima start \
  --activate \
  --arch aarch64 \
  --cpu 8 \
  --disk 300 \
  --kubernetes \
  --memory 18 \
  --mount-type virtiofs \
  --profile default \
  --verbose \
  --vm-type vz \
  --vz-rosetta
```

Installing several Python versions can be done via
[pyenv](https://github.com/pyenv/pyenv). We recommend to use
[Homebrew](https://brew.sh/):

```console
brew install pyenv
```

## Windows (Using WSL)

Windows Subsystem for Linux (WSL) allows you to run a Linux distribution
alongside your Windows installation. This is a good choice for REANA
development on Windows.

### Install WSL

1. Open PowerShell or Windows Command Prompt in administrator mode by
   right-clicking and selecting "Run as administrator."

2. Enter the following command to install WSL:

   ```powershell
   wsl --install
   ```

3. Follow the on-screen instructions to complete the installation. This command
   will enable the Windows Subsystem for Linux feature and download a Linux
   distribution of your choice from the Microsoft Store.

4. After the installation is complete, you'll need to restart your machine.

5. Once your machine has restarted, open the Microsoft Store and search for a
   Linux distribution (e.g., Ubuntu) and install it. This will set up your
   Linux environment on WSL.

6. Launch the Linux distribution you installed from the Start menu or by typing
   its name in the command prompt.

More information on installing WSL can be found [here](https://learn.microsoft.com/en-us/windows/wsl/install).

### Set Up Development Tools in WSL

After you have WSL installed and a Linux distribution set up, you can follow
the <a href="#Linux">Linux instructions</a> mentioned earlier to set up the
required development tools for REANA inside your WSL environment.

Remember that with WSL, you have the flexibility to run Linux-based development
tools while still using your Windows system.

## Next steps

The next step is to fork and clone REANA source code to have it available
locally. Please proceed to [[Cloning sources]].
