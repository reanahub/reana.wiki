## Contents

1. <a href="#About">About</a>
2. <a href="#Every-line-of-code-should-be-seen-by-another-pair-of-eyes">Every line of code should be seen by another pair of eyes</a>
3. <a href="#Every-PR-should preserve-or-increase-code-coverage">Every PR should preserve or increase code coverage</a>
4. <a href="#Check-it-as-a-black-box">Check it as a black box</a>
5. <a href="#Check-it-as-a-white-box">Check it as a white box</a>
6. <a href="#Next-steps">Next steps</a>

## About

This wiki page summarises our principles and practices as to reviewing pull
requests.

## Every line of code should be seen by another pair of eyes

We don't push code directly into any of the REANA repositories on GitHub. Every
line of code should be seen by another person than the developer. We therefore
require code reviews. These can be sometimes light, based upon reading the code
differences, but more often than not they should require full testing and
attention to detail.

## Every PR should preserve or increase code coverage

If the pull request is not green, it isn't finished. Please always make the CI
pass first before asking for review.

There are exceptional cases where a pull request set may be red. For example,
if implementing some feature requires to touch several REANA cluster
components, such as `reana-job-controller` and `reana-workflow-controller`, as
well as some changes to the shared `reana-commons` component. Here it is very
well possible that a PR to `reana-job-controller` wouldn't be "green" until a
new version of `reana-commons` is released on PyPI.  What we do in these cases
is the following. We review the pull request set as if it were all green, and
then we release the approved `reana-commons` on PyPI, and then upgrade PRs for
each other component of the PR set (i.e. `reana-job-controller` and
`reana-workflow-controller`) to depend on this newly released `reana-commons`
version. This should make the two pull requests to pass and be "green" again.
Moreover, the commits will be nicely atomic, declaring that this new
functionality in `reana-job-controller` is inherently dependent on some
`reana-commons` version.

## Check it as a black box

As a reviewer, you should first check whether the pull request is
understandable from the "outside". That is, the pull request surface should
make sense without reading the implementation. It is helpful to ask yourself
the following questions:

- Is the goal of the pull request understandable from the commit message?
- Is it working as it should? Does it pass the integration tests?
- Is the bug fix or the new feature announced in the `CHANGES.rst` file?

## Check it as a white box

As a reviewer, if the pull request works overall and it is understandable on
the "outside", it is time to look on the "inside".

- Does the implementation look good? Is the code idiomatic?
- Does the code follow the usual coding standards?
- Can the implementation fail for some corner cases?
- Is the runtime performance acceptable?
- Are all configuration variables centralised in one place and easy to alter?

## Next steps

Now that the pull request is reviewed, let's proceed with [[Integrating]] it.
