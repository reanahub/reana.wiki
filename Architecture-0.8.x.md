This page describes details of REANA cluster architecture for version **0.8.x**. This page is **Work in progress**

Notes:

1. the information presented here should be programming language independent

## Workflow statuses and possible transitions

Table of workflow statuses and their corresponding value in the database:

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
