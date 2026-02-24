[[assets/logo-reana.png]]

## Welcome

Welcome to the REANA Developer Wiki!

This wiki is intended for software developers working on the REANA team or
otherwise contributing to the REANA source code.

If you are a **researcher** interested in using REANA, please see the regular
[docs.reana.io](https://docs.reana.io) documentation website.

If you are a **cluster administrator** interested in deploying REANA on your
premises, please see [the "Administration" section of docs.reana.io](https://docs.reana.io/administration/)
documentation website instead.

## What is REANA?

[REANA](https://www.reana.io/) is a reproducible analysis platform allowing
researchers to run containerised data analyses on remote compute clouds.

The analysis is structured based on four questions: (i) where is the input data
and parameters, (ii) what code is used to analyse the data, (iii) which
computing environments are used to run the analysis code, and (iv) what are the
computational steps taken to arrive at the results.

REANA supports several declarative workflow systems
([CWL](https://www.commonwl.org/),
[Snakemake](https://snakemake.readthedocs.io/en/stable/),
[Yadage](https://yadage.readthedocs.io/en/latest/)), parses the workflow
specification described by the researcher and dispatches its computational
steps to several supported compute backends
([Kubernetes](https://kubernetes.io/),
[HTCondor](https://research.cs.wisc.edu/htcondor/),
[Slurm](https://slurm.schedmd.com/documentation.html)). The reproducibility of
computations is assisted by means of using software containers
([Docker](https://www.docker.com/), [Singularity](https://apptainer.org/)) that
fully encapsulate the computational environment.

REANA allows researchers to launch multiple analysis runs with various input
parameters, open interactive Jupyter notebooks on the workspace whilst the
analysis is running, maintain and compare list of past runs, share results with
colleagues over the web interface, and more.

Thanks to the declarative programming approach and the support for multiple workflow engines and multiple
compute backends, REANA also allows using hybrid computational workflow
paradigm where parts of the analysis is run on one compute backend whilst the
other parts of the analysis are seamlessly dispatched to other compute backend
based on high-throughput or high-performance computing needs of the step at
hand.

For more information on REANA, please read:

- [Search for computational workflow synergies in reproducible research data analyses in particle physics and life sciences](https://repository.cern/records/6h0hf-7ck72), 14th eScience IEEE International Conference, Amsterdam, Netherlands, 29 October - 1 November 2018.
- [Open is not enough](https://doi.org/10.1038/s41567-018-0342-2). _Nature Physics_ **15** (2019) 113-119.
- [Open science: A vision for collaborative, reproducible and reusable research](https://cerncourier.com/open-science-a-vision-for-collaborative-reproducible-and-reusable-research/). _CERN Courier_, 11 March 2019.
- [Support for HTCondor high-throughput computing workflows in the REANA reusable analysis platform](https://repository.cern/records/4dbhg-08y67), 15th eScience IEEE International Conference, San Diego, United States, 24-27 September 2019.
- [REANA: A system for reusable research data analyses](http://dx.doi.org/10.1051/epjconf/201921406034), _EPJ Web Conf_ **214** (2019) 06034.
- [Scalable declarative HEP analysis workflows for containerised compute clouds](https://doi.org/10.3389/fdata.2021.661501), _Front. Big Data_, 07 May 2021.
- [Facilitating future open data reuse via continuous integration of actionable data analysis examples](https://zenodo.org/records/10263204), PV 2023 Conference, Geneva, Switzerland, 2-4 May 2023.
- [Scalable ATLAS pMSSM computational workflows using containerised REANA reusable analysis platform](https://doi.org/10.1051/epjconf/202429504035), _EPJ Web Conf._ **295** (2024) 04035
- [Benchmarking massively-parallel Analysis Grand Challenge workflows using Snakemake and REANA](https://doi.org/10.1051/epjconf/202533701168), _EPJ Web Conf._ **337** (2025) 01168

If you would like to cite REANA, please cite our "architecture" paper:

- T. Šimko, L. Heinrich, H. Hirvonsalo, D. Kousidis and D. Rodríguez, "REANA: A system for reusable research data analyses", EPJ Web Conf **214** (2019) 06034. DOI: https://doi.org/10.1051/epjconf/201921406034

## First steps

If you are new to the REANA development, please see [[Before you start]].
