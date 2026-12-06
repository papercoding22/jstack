# Process Execution

> Purpose: explain what a process execution is.
>
> Owner: Trung | Last reviewed: 2026-12-06

## Table of Contents

- [TL;DR](#tldr)
- [Background Context](#background-context)
- [Entity properties](#entity-properties)
- [Status](#status)
- [Process handoff](#process-handoff)
- [Rules](#rules)

## TL;DR

A process execution is one run of a process for one task. Its record, the process handoff, shows what happened and where to resume.

## Background Context

A [process](process.md) is a reusable set of steps. A [workflow execution](workflow-execution.md) is one run of a whole workflow; it contains many process executions. The executor is the role that runs the steps. The orchestrator is the role that decides what runs next.

Example: running `clarify-gaps` for the price sorting feature is one process execution. Running it again after a failure is another.

## Entity properties

Think of `processExecution` as a database table. Each attempt is one row. The values are written in YAML at the top of the handoff file.

| Property | Type | Required | Key | Meaning |
|---|---|---|---|---|
| `executionId` | string | yes | Primary key, foreign key to `workflowExecution.id` | The workflow execution |
| `phaseId` | string | yes | Primary key | Phase of the task |
| `stageId` | string | yes | Primary key | Stage of the task |
| `taskId` | string | yes | Primary key | Task being carried out |
| `round` | integer | for a stage with rounds | Primary key | The round the task belongs to, starting at 1. Empty if the stage has no rounds |
| `itemId` | string | for a repeated task | Primary key | The item the task runs for, such as `WI-1`. Empty if the task is not repeated |
| `attempt` | integer, from 1 | yes | Primary key | Raised on each retry |
| `workflowId` | string | yes | Foreign key to `workflow.id` | Workflow being run |
| `processId` | string | yes | Foreign key to `process.id` | Process being run |
| `role` | string | no | Foreign key to a file in `roles/` | Role the executor takes on, copied from the task. Empty for none |
| `processVersion` | integer | yes | | Version of the process used |
| `status` | see [Status](#status) | yes | | State of this attempt |
| `currentStep` | string | yes | | Step running or last run |
| `startedAt` | date and time | yes | | When it started |
| `updatedAt` | date and time | yes | | Last change |
| `finishedAt` | date and time | when finished | | Empty until it ends |

`executionId` is unique only within its feature and workflow, so a real database would need a globally unique ID or those keys too.

## Status

| Status | Meaning |
|---|---|
| `running` | Steps are in progress |
| `waiting_for_input` | A person must answer |
| `completed` | All acceptance criteria pass |
| `failed` | It could not finish or a check failed |
| `cancelled` | The run was ended |

```text
running ⇄ waiting_for_input
running → completed | failed
running or waiting_for_input → cancelled
```

A `failed` or `completed` attempt never runs again. A retry creates a new attempt.

## Process handoff

The handoff is the record of a process execution. Both are one file, `handoffs/<taskId>.attempt-<n>.md`. A stage with rounds adds `.round-<r>` after the task ID, and a repeated task adds `.<itemId>`. For example, `handoffs/handle-comment.round-2.C-5.attempt-1.md`. It is made from [the template](../../templates/workflow-entities/process-handoff.md).

It holds inputs and outputs, step results, a journal, findings, questions and answers, decisions, errors, artifacts and the final result.

It is the only handoff in the engine. Task, stage, phase and workflow progress is worked out from these files.

## Rules

- Create the file before the first step.
- Update it at the start and end of every step.
- Add to the history; do not overwrite it.
- Resume from the last completed step. Check a half-finished step before repeating it, especially if it changes something outside the run.
- Retry at most 2 times, then ask a person.
- The orchestrator decides on retries and what runs next. The executor does not.
