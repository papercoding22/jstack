# Workflow

> Purpose: explain what a workflow is.
>
> Owner: Trung | Last reviewed: 2026-12-06

## Table of Contents

- [TL;DR](#tldr)
- [Background Context](#background-context)
- [What a workflow defines](#what-a-workflow-defines)
- [Entity properties](#entity-properties)
- [Starting a workflow](#starting-a-workflow)
- [Definition and execution](#definition-and-execution)

## TL;DR

A workflow is a reusable recipe for a piece of work. It lists the phases to go through, in order, and says when the work is done.

## Background Context

An AI agent given a large task in one go can skip steps or lose track between sessions. A workflow writes the steps down once, so every run follows the same path.

```text
Workflow → Phase → Stage → Task → Process → Steps
```

A workflow has one or more phases. See [phase.md](phase.md).

## What a workflow defines

| Part | Question it answers |
|---|---|
| Goal | What is true when it succeeds? |
| When to use it | Which requests fit? |
| Inputs and outputs | What goes in and what comes out? |
| Phases | What are the major parts, in order? |
| Stages | What happens inside each phase, in order? |
| Completion criteria | When is it done? |

Each workflow lives in `workflows/<workflow-id>/workflow.md`. Copy [the template](../../templates/workflow-entities/workflow.md) to create one. All workflows are listed in [workflows.md](../../workflows/workflows.md).

Example: [build-fe-feature](../../workflows/build-fe-feature/workflow.md) takes a feature described in a spec, a design or a short idea, and ends with a pull request.

## Entity properties

Think of `workflow` as a database table. Each definition file is one row, and each property is a column. The values are written in YAML, a simple `key: value` text format, between the `---` lines at the top of the file.

| Property | Type | Required | Key | Meaning |
|---|---|---|---|---|
| `id` | string | yes | Primary key | Unique name; same as the folder name |
| `name` | string | yes | | Readable name |
| `description` | string | yes | | One sentence about the workflow |
| `version` | integer, from 1 | yes | | Raise it when the definition changes; each run records it |
| `status` | `draft`, `active`, `deprecated` | yes | | State of the definition, not of a run |

Example row:

```yaml
id: "build-fe-feature"
name: "Build FE Feature"
description: "Workflow for building a front-end feature"
version: 2
status: draft
```

Relationship: one workflow has many [phases](phase.md).

## Starting a workflow

A workflow does nothing by itself. You start a run with a plain request, and the orchestrator creates a [workflow execution](workflow-execution.md). See [how a workflow is started and managed](workflow-execution.md#how-a-workflow-is-started-and-managed).

## Definition and execution

- A **definition** says what should happen. It is the `workflow.md` file.
- An **execution** is one run of that definition, with its own progress.

Example: building price sorting and building a search box are two executions of `build-fe-feature`. Run progress is never written into the definition.
