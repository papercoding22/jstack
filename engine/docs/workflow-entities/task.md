# Task

> Purpose: explain what a task is.
>
> Owner: Trung | Last reviewed: 2026-12-06

## Table of Contents

- [TL;DR](#tldr)
- [Background Context](#background-context)
- [What a task defines](#what-a-task-defines)
- [Entity properties](#entity-properties)
- [Repeated tasks](#repeated-tasks)
- [Task status](#task-status)
- [Task and process](#task-and-process)
- [Rules](#rules)

## TL;DR

A task is one piece of work inside a stage. It says what must be done. Exactly one process says how.

## Background Context

A [stage](stage.md) is a group of related tasks. Each task is carried out by one [process](process.md), which has one or more steps. A task has no file of its own. It is one row in its stage's Processes table.

Example: the stage `02-analyze-and-clarify` has three tasks: `analyze-requirement`, `analyze-design` and `clarify-gaps`. The task `clarify-gaps` is carried out by the process `clarify-gaps`.

## What a task defines

| Part | Question it answers |
|---|---|
| ID and name | What is it called? |
| Description | What must be done, in one sentence? |
| Depends on | Which tasks in the stage must finish first? |
| Repeat for | Does it run once, or once for each item of a list? |
| Process | Which process carries it out? |
| Role | Which role, if any, the executor takes on while running it? |
| Process inputs and outputs | What value does it give to each input and output of the process? |

The first six are columns of the stage's Processes table. The values are in the stage's "Process inputs and outputs" section, one sub-section per task.

## Entity properties

Think of `task` as a database table. Each row of a stage's Processes table is one row of the table.

| Property | Type | Required | Key | Meaning |
|---|---|---|---|---|
| `workflowId` | string | yes | Primary key, foreign key to `stage` | Taken from the folder path; not written in the file |
| `phaseId` | string | yes | Primary key, foreign key to `stage` | Taken from the folder path; not written in the file |
| `stageId` | string | yes | Primary key, foreign key to `stage.id` | Taken from the folder path; not written in the file |
| `id` | string | yes | Primary key | Short name in lowercase with hyphens; unique within its workflow |
| `name` | string | yes | | Readable name |
| `description` | string | yes | | One sentence about the task |
| `dependsOn` | list of task IDs | yes | Foreign key to `task.id` | Tasks in the same stage that must be done first; `none` if there are none |
| `repeatFor` | string | yes | | `none` to run the task once. Otherwise a table of items and the file it is in, and the task runs once for each row. See [Repeated tasks](#repeated-tasks) |
| `processId` | string | yes | Foreign key to `process.id` | The one process that carries it out |
| `roleId` | string | yes | Foreign key to a file in `roles/` | The role the executor takes on, or `none`. See [roles](../../roles/) |

Example row, from `02-analyze-and-clarify`:

| ID | Name | Description | Depends on | Repeat for | Process | Role |
|---|---|---|---|---|---|---|
| clarify-gaps | Clarify Gaps | Ask about missing or conflicting information | analyze-requirement, analyze-design | none | clarify-gaps | none |

Relationships: each task belongs to one stage and uses one process. One process can be used by many tasks. A task is run many times only if it is retried.

## Repeated tasks

Some work is done once for each item of a list that is only known later. For example, a plan lists work items, and each one is coded separately. A repeated task is written once in the stage, and the run makes one copy for each item.

Example, from the Implement phase:

| ID | Name | Description | Depends on | Repeat for | Process | Role |
|---|---|---|---|---|---|---|
| implement-work-item | Implement Work Item | Code one work item and check it | none | Work items in `02-plan-implementation/02-write-plan/implementation-plan.md` | implement-work-item | senior-frontend |

How it works:

- **The list.** `Repeat for` names a table and its file. Each row is one item. The first column is the item ID, such as `WI-1`. A column named `Depends on` is optional and lists item IDs.
- **Only some rows.** `Repeat for` can limit the list, such as "Blocking findings in `code-review.md`". Then only the rows that fit are items.
- **When it is read.** The orchestrator reads the list when the first item is about to start. In a stage with rounds, it reads the list again at the start of each round, and the items are the rows of that round. It records the item IDs in History, and the list is fixed for the run.
- **One run per item.** Each item has its own process execution, handoff and retries. The handoff file is `handoffs/<taskId>.<itemId>.attempt-<n>.md`, and its header has `itemId`. In a stage with [rounds](stage.md#rounds), `.round-<r>` follows the task ID.
- **The task gives the process its item.** In the stage's "Process inputs and outputs", a value can refer to the item, such as "the row of `<item-id>` in the Work items table".
- **Order.** Items run one at a time, in the order of the table. An item starts when the items it depends on are complete.
- **No items.** If the list has no rows, the task is complete at once with zero items. The orchestrator records this in History.
- **Done.** The task is complete when every item is complete. If an item fails after its retries, the orchestrator stops and asks the person.

The process stays the same. It never knows how many items there are.

## Task status

A task has no status property. Its status is read from the [process handoff](process-execution.md#process-handoff) of its latest attempt. For a repeated task, read each item the same way. The task is completed when every item is completed.

| Status | How to tell |
|---|---|
| Not started | No handoff exists |
| Running | The latest handoff is `running` |
| Waiting for input | The latest handoff is `waiting_for_input` |
| Completed | The latest handoff is `completed` |
| Failed | The latest handoff is `failed` and no retry has started |
| Skipped | No handoff exists, and History in `workflow-execution.md` says why |

A retry is a new attempt with a new handoff. The old one stays as it is.

## Task and process

| | Task | Process |
|---|---|---|
| Says | What must be done, here | How to do one kind of work |
| Lives in | A row of the stage's Processes table | `processes/<process-id>.md` or the stage's `processes/` folder |
| Reusable | No. It belongs to one stage | Yes. Many tasks can use it |
| Run record | A process execution, saved as a handoff | None. It is a definition |

The task gives the process its context. So the process never names a feature, stage or output file.

## Rules

- Each task is carried out by exactly one process.
- A task never coordinates several processes.
- A task can depend only on tasks in its own stage.
- A task starts when the tasks it depends on are complete or skipped.
- Task IDs are unique within a workflow, because a handoff file is named after the task. See [Process execution](process-execution.md#process-handoff).
- Item IDs are unique within their list.
- A repeated task still has exactly one process.
- A task has no orchestrator or handoff of its own beyond its process execution.
- A task is skipped only when its stage says so, and the reason is recorded in History.
