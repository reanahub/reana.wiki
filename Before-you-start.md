## Contents

1. <a href="#Read-up-about-computational-reproducibility">Read up about computational reproducibility</a>
2. <a href="#Install-and-use-REANA-as-a-researcher">Install and use REANA as a researcher</a>
3. <a href="#Next-steps">Next steps</a>

## Read up about computational reproducibility

Before you start with the REANA software development itself, it is important to
familiarise yourself with the topics of open science, data preservation and
reuse, scientific replicability and computational reproducibility.

Amongst good overview papers to check out are:

- [Reproducibility and Replicability in Science](https://www.nap.edu/read/25303/chapter/1)
  (2019), National Academic Press, DOI 10.17226/25303, 256 pages.
- [Reproducibility of scientific results in the EU](https://op.europa.eu/en/publication-detail/-/publication/6bc538ad-344f-11eb-b27b-01aa75ed71a1)
  (2020), European Commission, DOI 10.2777/341654, 30 pages.

## Install and use REANA as a researcher

The next step is to familiarise yourself with REANA from the point of view of a
researcher. You would consider REANA as a black box where you run computational
analyses, without especially caring about knowing what is "inside" the box.

Please do the following:

1. Install REANA on your laptop in a [researcher-friendly
   manner](https://docs.reana.io/administration/deployment/deploying-locally/#for-researchers).
   This will require to set up Docker, Kubernetes, Kind and Helm, and allow you
   to develop basic familiarity with those technologies.

2. Run several [REANA analysis
   examples](https://github.com/reanahub/reana-demo-root6-roofit) on your local
   instance. Try to understand the general flow. Observe Kubernetes pods
   starting and stopping as the workflow runs.

3. Skim briefly through [CWL tutorial](https://www.commonwl.org/user_guide/) or
   [Snakemake
   tutorial](https://snakemake.readthedocs.io/en/stable/tutorial/tutorial.html)
   to get a feeling for how a researcher would express the analysis
   computations in a declarative way. The reading doesn't have to be detailed
   if you are not going to work on CWL or Snakemake; just to get the basic
   ideas.

4. Explore `reana-client` command-line client options. Use `--help` to discover
   the functionality and try out various commands.

5. Explore REANA web user interface on your local installation at
   https://localhost:40334.

## Next steps

Once you are comfortable using REANA as a black box on your laptop, run and
modify example analyses as researcher would, we can proceed with exploring
what's inside the box.

Please continue to [[Setting up your system]] in order to start with REANA
developments.
