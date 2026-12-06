# Phase

> Purpose: explain what a phase is.
>
> Owner: Trung | Last reviewed: 2026-12-06

## Table of Contents

- [TL;DR](#tldr)
- [Background Context](#background-context)
- [What a phase defines](#what-a-phase-defines)
- [Entity properties](#entity-properties)
- [Rules](#rules)

## TL;DR

A phase is a major part of a workflow. It ends with a clear result that the next phase can build on.

## Background Context

A [workflow](workflow.md) is a reusable recipe for a piece of work. Phases split it into milestones. A phase contains one or more stages, which are smaller groups of work. See [stage.md](stage.md).

## What a phase defines

| Part | Question it answers |
|---|---|
| Goal | What is true when it succeeds? |
| Inputs and outputs | What does it need and produce? |
| Entry and exit criteria | When can it start, and when is it done? |
| Stages | What happens inside, in order? |
| Human approval | Must a person approve before the next phase? |

Each phase lives in `workflows/<workflow-id>/<phase-id>/phase.md`. Copy [the template](../../templates/workflow-entities/phase.md) to create one.

Example: [Define Feature](../../workflows/build-fe-feature/01-define-feature/phase.md) turns a ticket or idea into an approved `feature-spec.md`.

## Entity properties

Think of `phase` as a database table. Each definition file is one row, and each property is a column. The values are written in YAML, a simple `key: value` text format, between the `---` lines at the top of the file.

| Property | Type | Required | Key | Meaning |
|---|---|---|---|---|
| `workflowId` | string | yes | Primary key, foreign key to `workflow.id` | Taken from the folder path; not written in the file |
| `id` | string | yes | Primary key | Same as the folder name; unique within its workflow |
| `name` | string | yes | | Readable name |
| `description` | string | yes | | One sentence about the phase |
| `sequence` | integer, from 1 | yes | | Position in the workflow; unique within it |
| `status` | `draft`, `active`, `deprecated` | yes | | State of the definition, not of a run |
| `requiresApproval` | boolean | yes | | Whether a person must approve before the next phase |

A primary key identifies one row; here it is `workflowId` and `id` together. A foreign key points to a row in another table.

Example row, from `workflows/build-fe-feature/`:

```yaml
id: "01-define-feature"
name: "Define Feature"
description: "Turn the initial inputs into an approved feature spec"
sequence: 1
status: draft
requiresApproval: true
```

Relationships: each phase belongs to one [workflow](workflow.md) and has many stages.

## Rules

- Outputs are saved in the folder of the stage that produces them, inside the feature folder.
- Phases run in the order the workflow lists them.
- The next phase starts only when the exit criteria are met.
- If a phase requires approval, the next phase waits for it.
- A phase has no orchestrator or handoff of its own. One orchestrator (the part that decides what runs next) controls the whole workflow.
- Phase progress is worked out from the records of its tasks' processes, called process handoffs.
