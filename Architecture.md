This page describes high-level architecture of the REANA platform for version **0.8.x**, **0.9.x**.

## Contents

1. <a href="#Overview">Overview</a>

## Overview

Here you can find an overview diagram (and its [drawio
source](assets/reana_general_architecture_diagram.drawio)) of the REANA architecture.
It describes *some* common operations and components. This is a good starting point before diving into the codebase.

![REANA platform general architecture diagram](assets/reana_general_architecture_diagram.png)

Researchers (Users) can interact with REANA platform via two different ways:

- [reana-client](https://github.com/reanahub/reana-client), command line tool
- [reana-ui](https://github.com/reanahub/reana-ui), web app

Summary of core platform components:

- **rest-api (reana-server)**, REST API server, processes and dispatches requests from users to internal REANA services;
- **workflow scheduler**, service responsible for scheduling workflows from different users based on scheduling rules;
- **rest-api (reana-workflow-controller)**, internal REST API responsible for managing workflows (create, start workflows, etc.);
- **reana-workflow-engine-xxxx**, controls execution of a *single* workflow of some type like Yadage, CWL, Snakemake or Serial;
- **reana-job-controller**, works alongside workflow engine and dispatches workflow jobs to different clusters like Kubernetes, HTCondor or Slurm;
- **reana-message-broker**, RabbitMQ message broker used for distributing messages for workflows scheduling and progress updates;
- **job-status-consumer**, receives update messages from all running workflows via queue, updates database;
- **SQL database (DB)**, depending on a setup, can be connected to REANA from outside, or hosted as part of REANA cluster.
