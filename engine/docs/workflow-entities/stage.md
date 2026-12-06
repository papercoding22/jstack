# Stage

> Purpose: explain what a stage is.
>
> Owner: Trung | Last reviewed: 2026-12-06

## Table of Contents

- [TL;DR](#tldr)
- [Background Context](#background-context)
- [What a stage defines](#what-a-stage-defines)
- [What a stage contains](#what-a-stage-contains)
- [Entity properties](#entity-properties)
- [Human approval](#human-approval)
- [Rounds](#rounds)
- [Rules](#rules)

## TL;DR

A stage is a group of related tasks inside a phase. It ends when all its tasks are done and its exit criteria pass.

## Background Context

A [phase](phase.md) is a major part of a [workflow](workflow.md). Stages split it into steps a person can follow. Each stage has one or more tasks, and each task is carried out by one [process](process.md).

Example: the Define Feature phase has three stages: Collect Inputs, Analyze and Clarify, and Write Spec.

## What a stage defines

| Part | Question it answers |
|---|---|
| Goal | What is true when it succeeds? |
| Inputs and outputs | What does it need and produce? |
| Processes | Which tasks are done, which process carries out each, and which tasks must finish first? |
| Process inputs and outputs | What value does each task give to its process? |
| Rules | What must the agent always or never do here? |
| Human approval | Must a person approve the stage's output before the next stage? |
| Rounds | Can the stage's tasks run again in a new round? |
| Exit criteria | When is it done? |

Each stage lives in `workflows/<workflow-id>/<phase-id>/<stage-id>/stage.md`. Copy [the template](../../templates/workflow-entities/stage.md) to create one.

Example: [Analyze and Clarify](../../workflows/build-fe-feature/01-define-feature/02-analyze-and-clarify/stage.md) reads the focused sources, then asks about gaps.

## What a stage contains

A stage always has tasks. It may also hold process files for those tasks.

| Kind | What the stage folder holds | Where the processes are |
|---|---|---|
| Tasks only | `stage.md` | In `engine/processes/`. The tasks refer to them, and other stages can reuse them. |
| Tasks and processes | `stage.md` and a `processes/` folder | In the stage folder. They carry out this stage's tasks and are not shared. |

```text
02-analyze-and-clarify/
├── stage.md
└── processes/            # Only when the stage has its own processes
    └── analyze-design.md
```

In both kinds, each task is carried out by exactly one process, and a task never coordinates several processes. A process used by more than one stage should move to `engine/processes/`.

Example: `02-analyze-and-clarify` is a tasks-only stage. Its `clarify-gaps` task uses the shared process [clarify-gaps](../../processes/clarify-gaps.md).

## Entity properties

Think of `stage` as a database table. Each stage file is one row. The values are written in YAML at the top of the file.

| Property | Type | Required | Key | Meaning |
|---|---|---|---|---|
| `workflowId` | string | yes | Primary key, foreign key to `phase` | Taken from the folder path; not written in the file |
| `phaseId` | string | yes | Primary key, foreign key to `phase.id` | Taken from the folder path; not written in the file |
| `id` | string | yes | Primary key | Same as the folder name; unique within its phase |
| `name` | string | yes | | Readable name |
| `description` | string | yes | | One sentence about the stage |
| `sequence` | integer, from 1 | yes | | Position in the phase; unique within it |
| `status` | `draft`, `active`, `deprecated` | yes | | State of the definition, not of a run |
| `requiresApproval` | boolean | yes | | `true`: wait for a person to approve the stage's output before the next stage. See [Human approval](#human-approval) |
| `rounds` | boolean | yes | | `true`: the stage's tasks can run again in a new round. See [Rounds](#rounds) |

Example row, from `workflows/build-fe-feature/01-define-feature/`:

```yaml
id: "02-analyze-and-clarify"
name: "Analyze and Clarify"
description: "Read the focused sources and resolve gaps"
sequence: 2
status: draft
```

Relationships: each stage belongs to one [phase](phase.md) and has many tasks. A [task](task.md) is a row in the stage's Processes table, with its own ID, dependencies and process.

## Human approval

A stage with `requiresApproval: true` stops when its tasks are done, so that a person can approve its output before the next stage starts. This is for an output that a person must act on in the middle of a phase. For example, pull request text is approved before the person opens the pull request.

The stage's "Human approval" section says what the person reviews and what happens if they ask for changes. It works like the [phase](phase.md) approval: the orchestrator sets `status: approved`, `approvedBy` and `approvedAt` in the output and records the decision.

## Rounds

A stage with `rounds: true` can run its tasks again as a new round. This is for work that repeats with new input, such as review comments that arrive in batches. When all tasks of a round are complete, the orchestrator asks the person: another round, or done.

- The stage's "Rounds" section says what starts a round and what ends the stage.
- A new round makes new attempts of every task in the stage. A [repeated task](task.md#repeated-tasks) reads its list again.
- Outputs are added to, not replaced. Earlier rounds stay in the file.
- A handoff of a round has `round` in its header and `.round-<r>` in its file name.
- The stage is complete when the person says it is done. There is no limit on rounds.

## Rules

- Stages run in the order the phase lists them.
- The next stage starts only when the exit criteria are met.
- Tasks inside a stage can run in any order that respects their dependencies.
- A task can be repeated once for each item of a list. See [Repeated tasks](task.md#repeated-tasks).
- A stage has no orchestrator or handoff of its own. Its progress is worked out from the handoffs of its tasks.
- The stage gives each process its context, so processes stay reusable.
- Outputs of a stage are saved in `<phase-id>/<stage-id>/` of the feature folder.
- A stage never holds a process that no task uses.
