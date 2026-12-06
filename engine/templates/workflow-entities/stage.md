---
id: "{{stage-id}}"                  # Same as the folder name, e.g. 01-collect-inputs
name: "{{Stage Name}}"
description: "{{One sentence about the stage}}"
sequence: 1                         # Position of this stage in the phase
status: draft                       # Definition status: draft | active | deprecated
requiresApproval: false             # true: wait for a person to approve the output before the next stage
rounds: false                       # true: the tasks can run again in a new round
---

# {{Stage Name}}

> Purpose: {{one sentence that says what this document is for}}.
>
> Owner: {{name}} | Last reviewed: {{YYYY-MM-DD}}

## Table of Contents

- [TL;DR](#tldr)
- [Background Context](#background-context)
- [Goal](#goal)
- [Inputs and outputs](#inputs-and-outputs)
- [Processes](#processes)
- [Process inputs and outputs](#process-inputs-and-outputs)
- [Rules](#rules)
- [Human approval](#human-approval)
- [Rounds](#rounds)
- [Exit criteria](#exit-criteria)

## TL;DR

{{What this stage does and its result, in 1-3 sentences.}}

## Background Context

{{Only what the reader needs to understand the rest: where this stage fits and any new terms.}}

## Goal

{{What is true when this stage succeeds.}}

## Inputs and outputs

| Type | Item | Description |
|---|---|---|
| Input | {{item}} | {{what it is and where it comes from}} |
| Output | {{item}} | {{what it is and where it is saved}} |

## Processes

Each task is carried out by exactly one process. A task can repeat once for each row of a table of items. See [Repeated tasks](../../docs/workflow-entities/task.md#repeated-tasks).

| ID | Name | Description | Depends on | Repeat for | Process | Role |
|---|---|---|---|---|---|---|
| {{task-id}} | {{Task Name}} | {{one sentence}} | {{task-id or none}} | {{none, or the table of items and its file}} | {{process-id}} | {{role-id or none}} |

## Process inputs and outputs

For each task, give a value for every input and output its process declares.

### {{task-id}}

| Name | Value |
|---|---|
| `{{inputOrOutputName}}` | {{file, earlier result or text}} |

## Rules

- {{rule the agent must follow in this stage, or "None."}}

## Human approval

{{If requiresApproval is true: what the person reviews, and what happens if they request changes. If false: write "Not required."}}

## Rounds

{{If rounds is true: what starts a round, what the person is asked after each round, and what ends the stage. If false: write "Not used."}}

## Exit criteria

- [ ] {{condition}}
