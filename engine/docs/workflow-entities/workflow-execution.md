# Workflow Execution

> Purpose: explain what a workflow execution is.
>
> Owner: Trung | Last reviewed: 2026-12-06

## Table of Contents

- [TL;DR](#tldr)
- [Background Context](#background-context)
- [Entity properties](#entity-properties)
- [Status](#status)
- [Where an execution lives](#where-an-execution-lives)
- [How a workflow is started and managed](#how-a-workflow-is-started-and-managed)
- [Rules](#rules)

## TL;DR

A workflow execution is one run of a workflow on one feature. It records where the run is, so any later session can continue it.

## Background Context

A [workflow](workflow.md) is a reusable definition. An execution is one use of it. The orchestrator is the role that decides what runs next. A process handoff is the record of one process run.

Example: running `build-fe-feature` on price sorting creates one execution.

## Entity properties

Think of `workflowExecution` as a database table. Each run is one row. The values are written in YAML at the top of `workflow-execution.md`.

| Property | Type | Required | Key | Meaning |
|---|---|---|---|---|
| `featureId` | string | yes | Primary key | Feature being worked on: the name of the feature folder |
| `featureFolder` | path | yes | | The [feature folder](#feature-folder-and-repository) |
| `repo` | path | when a stage needs it | | The [repository](#feature-folder-and-repository) |
| `workflowId` | string | yes | Primary key, foreign key to `workflow.id` | Workflow being run |
| `id` | string | yes | Primary key | Run number, such as `run-001` |
| `workflowVersion` | integer | yes | | Version of the definition used |
| `status` | see [Status](#status) | yes | | State of the run |
| `currentPhase` | string | yes | Foreign key to `phase.id` | Active phase |
| `currentStage` | string | yes | | Active stage |
| `startedAt` | date and time | yes | | When the run started |
| `updatedAt` | date and time | yes | | Last change |
| `finishedAt` | date and time | when finished | | Empty until the run ends |

Relationships: one feature folder has many executions. One execution has many process handoffs.

## Status

| Status | Meaning |
|---|---|
| `pending` | Created, not started |
| `running` | Work is in progress |
| `waiting_for_input` | A question or approval is needed |
| `paused` | A person stopped it for now |
| `completed` | All completion criteria are met |
| `failed` | It cannot continue after retries |
| `cancelled` | A person ended it |

```text
pending → running → completed
running ⇄ waiting_for_input
running ⇄ paused
running → failed → running (only if a person asks to retry)
any unfinished status → cancelled
```

## Feature folder and repository

The engine works in two places. Whoever starts a run gives their paths, and the engine knows nothing else about where it is used.

| Name in the definitions | What it is | What the engine may do there |
|---|---|---|
| `<feature-folder>` | The folder of one feature | Read and write anything. Outputs and run records go here |
| `<repo>` | The code repository of the app | Read it. From phase 3, create the feature branch and commit to it |

The orchestrator writes both paths into the run header, `featureFolder` and `repo`. Every `<feature-folder>` and `<repo>` in a definition means these values. On resume, read them from the header.

## Where an execution lives

```text
<feature-folder>/workflow/<workflow-id>/<run-id>/
├── workflow-execution.md  # Made from the workflow execution template
└── handoffs/              # One file per task attempt (per item for a repeated task), from the process handoff template
```

## How a workflow is started and managed

One agent session plays two roles. As the **orchestrator**, it decides what runs next and keeps `workflow-execution.md`. As the **executor**, it runs one process and keeps its handoff. The files, not the chat, hold the state.

### Start

You start a run with the workflow ID, the feature folder and the repository: from phase 2 for `build-fe-feature`, from phase 1 for `build-ui-foundation`. For example: "Run `build-fe-feature` on the feature folder `features/price-sort`, with the repository at `code/admin`."

1. Check that the workflow and the feature folder exist.
2. Check the feature has no unfinished run of this workflow. If it has, ask whether to resume it.
3. Check for existing outputs, such as an approved `feature-spec.md`. Ask whether to reuse or redo each one. A reused output marks the stage that produces it as skipped.
4. Create the run folder.
5. Write `workflow-execution.md` from [the template](../../templates/workflow-entities/workflow-execution.md), with status `running`, the feature folder and repository paths, and the first phase and stage.

### Manage

Repeat until the run ends:

1. Read `workflow-execution.md` and the handoffs.
2. Pick a task in the current stage whose dependencies are complete or skipped. For a [repeated task](task.md#repeated-tasks), pick the next item. A skipped task has no handoff. Its reason is recorded in History.
3. Create its handoff and list it in `workflow-execution.md`.
4. Run its process as the executor. Update the handoff at the start and end of each step.
5. Check the handoff's acceptance criteria. If they pass, mark the task complete.
6. When all tasks pass the stage's exit criteria, move to the next stage. At the end of a phase, stop for approval if the phase requires it. On approval, apply what the phase says, such as marking the spec approved.
7. After the last phase, set the status to `completed`.

### Pause, wait and resume

| Situation | What happens |
|---|---|
| A process needs your answer | Save the questions and proposals in the handoff first. Set the handoff and run to `waiting_for_input`. |
| You stop for now | Set the run to `paused`. |
| A new session resumes | Say "Resume run `run-001` on this feature". The agent reads `workflow-execution.md` and the handoffs, then continues from the last completed step. |
| A step was half-done | Check what it changed before repeating it, especially anything outside the run. |

### Failure

If a check fails, the orchestrator starts a new attempt of that task, with a new handoff file. After 2 retries, it asks you. A run that cannot continue is `failed`. It runs again only if you ask. You can set `cancelled` at any time before the run ends.

### Limits

Files cannot lock a run. Use one session per run. Nothing enforces the rules, so the history in `workflow-execution.md` and the handoffs is how you check the agent.

The full rules for the orchestrator are in [orchestrator.md](../../orchestrator.md). The rules for the executor are in [executor.md](../../executor.md).

## Rules

- Only the orchestrator writes `workflow-execution.md`.
- A feature has at most one unfinished run per workflow.
- Progress and results of processes stay in their handoffs.
- Resume by reading `workflow-execution.md` and the handoffs, not chat history.
- Use one session per run. Files cannot lock it.
