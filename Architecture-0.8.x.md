This page describes details of REANA cluster architecture for version **0.8.x**. 
This page is **work in progress**.

Notes:

1. the information presented here **tries** be programming language independent 
to focus on general architecture instead of a specific programming language

# Workflow

Each workflow is identified with a unique *UUID*.

## Workflow statuses and possible transitions

Each workflow has a different status. Below you can find a table of workflow statuses 
and their corresponding values in the database:

| Name        | Value |
| ----------- |:-----:|
| created     | 0 |
| running     | 1 |
| finished    | 2 |
| failed      | 3 | 
| deleted     | 4 |
| stopped     | 5 |
| queued      | 6 | 
| pending     | 7 | 

Diagram of possible transitions:

[drawio](assets/workflow_statuses_transitions.drawio)

![Workflow transitions diagram](assets/workflow_statuses_transitions.png)

# Queues

REANA is using a queue system to pass messages between components.

Overview of the queues in REANA:

| Name                | Description |
| ------------------- |:-----------:|
| jobs-status         | contains messages that update status and logs of running workflow |
| workflow-submission | WIP |

## jobs-status queue

- **publishers:** workflow engines like Yadage, CWL, Serial or Snakemake
- **consumers:** single jobs status consumer

JSON schema of the message (WIP):

```json
{
  "$id": "reana/jobs-status-message.schema.json",
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "jobs-status message",
  "description": "Describes jobs-status queue message",
  "type": "object",
  "properties": {
    "workflow_uuid": {
      "description": "The unique UUID identifier for a workflow",
      "type": "string"
    },
    "status": {
      "description": "Status of a workflow (1 - running, 2 - finished, 3 - failed)",
      "type": "integer",
      "enum": [1, 2, 3]
    },
    "logs": {
      "description": "Workflow logs",
      "type": "string"
    },
    "message": {
      "type": "object",
      "properties": {
        "progress": {
          "engine_specific": {
            "type": "string"
          },
          "failed": {
            "$ref": "reana/jobs-status-message-progress-status.schema.json"
          },
          "total": {
            "$ref": "reana/jobs-status-message-progress-status.schema.json"
          },
          "running": {
            "$ref": "reana/jobs-status-message-progress-status.schema.json"
          },
          "finished": {
            "$ref": "reana/jobs-status-message-progress-status.schema.json"
          }
        }
      }
    }
  },
  "required": ["workflow_uuid", "status"]
}
```

```json
{
  "$id": "reana/jobs-status-message-progress-status.schema.json",
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "WIP",
  "description": "WIP",
  "required": ["total", "job_ids"],
  "type": "object",
  "properties": {
    "total": {
      "type": "integer"
    },
    "job_ids": {
      "type": "array",
      "items": {
        "type": "string"
      }
    }
  }
}
```
