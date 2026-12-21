## Contents

1. <a href="#Prerequisites">Prerequisites</a>
2. <a href="#Releasing-Python-packages">Releasing Python packages</a>
3. <a href="#Releasing-Docker-images">Releasing Docker images</a>
4. <a href="#Releasing-Helm-charts">Releasing Helm charts</a>
5. <a href="#Releasing-GitHub-actions">Releasing GitHub actions</a>

## Prerequisites

**1.** Make sure that the release branch (e.g. `maint-0.7` for bug fixes or master for new versions) has to:

- have a release commit as the last commit
- have a tag pointing to the last commit

**2.** Upgrade the base docker images of REANA components:

```console
cd ~/mysrc/
find . -name Dockerfile -exec grep 'FROM ' {} \; | awk '{print "docker pull " $2;}' | grep -v BUILDPLATFORM | sort -u | sh
```

**3.** Optionally, update all dependencies in cluster components:

**Note:** Make sure you are using the same version of Python
that is used in cluster components when updating dependencies.

```console
cd reana-workflow-engine-serial
grep 'pip-compile \-' requirements.txt | awk '{print substr($0,3) " -U"}' | sh
git commit -a -m 'installation: bump all dependencies'
```

**4.** Make sure the site runs well in production mode with all release branches:

```console
reana-dev git-status -c CLUSTER -c CLIENT -c reana
reana-dev run-ci -m /var/reana:/var/reana \
     --exclude-components=r-a-krb5,r-a-rucio,r-a-vomsproxy -c r-d-helloworld \
     --admin-email john.doe@example.org --admin-password xxxxxxxxx
```

## Releasing Python packages

```console
cd reana-db
reana-dev git-tag -c .
reana-dev release-pypi -c .
git push upstream tag 0.95.0a3
```

## Releasing Docker images

```console
cd ~/mysrc/reana-server
reana-dev git-clean -c .
reana-dev git-tag -c .
reana-dev release-docker -c .
reana-dev release-docker-copy -c .
git push upstream tag 0.95.0-alpha.3
```

**Note.** If needed, remember to build and push the REANA-Job-Controller image with HTCondor and Slurm support.

```console
# CERN image (amd64 only, due to HTCondor)
reana-dev release-docker -c reana-job-controller \
    --image-name reana-job-controller-htcondorcern-slurmcern \
    -b COMPUTE_BACKENDS=kubernetes,slurmcern,htcondorcern \
    --platform linux/amd64
reana-dev release-docker-copy -c reana-job-controller \
    --image-name reana-job-controller-htcondorcern-slurmcern

# Compute4PUNCH image (multi-arch, uses default platforms)
reana-dev release-docker -c reana-job-controller \
    --image-name reana-job-controller-compute4punch \
    -b COMPUTE_BACKENDS=kubernetes,compute4punch
reana-dev release-docker-copy -c reana-job-controller \
    --image-name reana-job-controller-compute4punch
```

## Releasing Helm charts

**1.** Upgrade to the latest cluster component versions:

```console
reana-dev helm-upgrade-components
```

**2.** Create new release tag locally, push release branch to GitHub, and clean your local GitHub Pages branch:

```console
reana-dev git-tag -c .
git clean -d -ff -x
git push upstream master
(git checkout gh-pages && git fetch upstream && git reset --hard upstream/gh-pages && git checkout -)
```

**3.** Bump the chart version and release it (`CR_TOKEN` should be a [GitHub personal token](https://github.com/settings/tokens) with `write:packages` permissions):

```console
read -s CR_TOKEN
export CR_TOKEN=$CR_TOKEN
cr upload --help | grep release-name-template # check whether you have cr>1.0.0 version with --r-n-t flag
reana-dev release-helm
(git checkout gh-pages && git log -1 -p && git push upstream gh-pages && git checkout -)
```

The new version will be visible in the [REANA Helm repository](https://reanahub.github.io/reana/) shortly after.

**Note.** Remember to merge `docs.reana.io`'s `next` branch if appropriate to have the latest docs, as well as updating `blog.reana.io` and `www.reana.io`.

## Releasing GitHub actions

REANA demo examples use the actions from `reana-github-actions` via its `v1` tag, so each 1.x release has to move this tag as well. A new major version needs its own tag, such as `v2`, and an update of the demo examples.

**1.** Merge a release commit that describes the new version in `CHANGELOG.md`, and tag it:

```console
cd reana-github-actions
git checkout master
git pull --ff-only upstream master
VERSION=1.3.0
git tag -a "v$VERSION" -m "release: $VERSION"
git push upstream "v$VERSION"
```

**2.** Create a GitHub release that shows the changelog entries of the new version:

```console
awk -v title="## $VERSION " 'index($0, title) == 1 {f=1; next} /^## /{f=0} f' CHANGELOG.md > /tmp/notes.md
cat /tmp/notes.md # check that the entries are there
gh release create "v$VERSION" -R reanahub/reana-github-actions --verify-tag --title "v$VERSION" --notes-file /tmp/notes.md
```

**3.** Move the `v1` tag to the new version. All demo examples will start using it immediately:

```console
git tag -f -a v1 -m "Workflow local runs and validation" "v$VERSION^{}"
git push --force upstream v1
```

**4.** Rerun the CI of a demo example to check that the new version works:

```console
REPO=reanahub/reana-demo-helloworld
RUN_ID=$(gh run list -R "$REPO" --branch master --workflow ci --limit 1 --json databaseId -q '.[0].databaseId')
gh run rerun -R "$REPO" "$RUN_ID"
```

GitHub can rerun only the runs of the last 30 days, so use another demo example if the latest run is older.

If there are problems, move the `v1` tag back to the previous version in the same way.
