## Contents

1. <a href="#Workflow-runs">Workflow runs</a>
2. <a href="#Workflow-statuses-and-possible-transitions">Workflow statuses and possible transitions</a>

## Workflow runs

Each workflow run is identified with a unique *UUID*.

In addition a workflow run has a name (e.g. `myanalysis`) and a run number
(e.g. `42`). The workflow name is the same throughout the analysis lifetime,
the run number is incremented every time the workflow is run, and the UUID is
generated each time anew.

It is also possible to restart workflows. In this case the workflow run number
is followed by a dot followed by a restart number.  Example:

```console
```

## Workflow statuses and possible transitions

The workflow run during its execution may take up different statuses, from its
creation to its conclusion. Below you can find a table of workflow statuses and
their corresponding values in the database:

| Status name | Value   | Description |
| ----------- | :-----: | ----------- |
| created     | 0       | To be Done  |
| running     | 1       | TBD         |
| finished    | 2       | TBD         |
| failed      | 3       | TBD         |
| deleted     | 4       | TBD         |
| stopped     | 5       | TBD         |
| queued      | 6       | TBD         |
| pending     | 7       | TBD         |

Here is the diagram (and its [drawio
source](assets/workflow_statuses_transitions.drawio)) of possible transitions
between different workflow statuses:

![Workflow transitions diagram](assets/workflow_statuses_transitions.png)
