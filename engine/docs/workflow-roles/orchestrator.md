# Orchestrator

> Purpose: explain what the orchestrator is and why a workflow has only one.
>
> Owner: Trung | Last reviewed: 2026-12-06

## Table of Contents

- [TL;DR](#tldr)
- [Background Context](#background-context)
- [What it is](#what-it-is)
- [Why only one](#why-only-one)
- [What it reads and writes](#what-it-reads-and-writes)
- [Example](#example)
- [Rules](#rules)

## TL;DR

The orchestrator is the role that runs a workflow. It decides what happens next. It does not do the work itself. It keeps its state in `workflow-execution.md`, so any session can continue the run.

## Background Context

A [workflow](../workflow-entities/workflow.md) has phases, stages and tasks. Something must decide which task is ready, start it, and check whether the stage, the phase and the run are done. That is the orchestrator's job. The work inside a task belongs to the [executor](executor.md).

At the MVP there is no program. The orchestrator is a role that an AI agent plays by following [orchestrator.md](../../orchestrator.md).

## What it is

Think of a site manager on a building project. The manager does not lay bricks. The manager decides which job is next, hands it to a worker, checks the result and records progress.

The orchestrator does the same for a [workflow execution](../workflow-entities/workflow-execution.md):

```text
read run state → pick the next task → hand it to the executor
      ↑                                        ↓
  move forward ← check the result ← read the process handoff
```

## Why only one

A sub-agent never becomes a second orchestrator. It only runs one task's process and writes the handoff. The orchestrator reads that handoff and decides what happens next.

- One place decides, so two parts of the workflow cannot disagree.
- The run position is stored in one file, so it is easy to read and to resume.
- Phases, stages and tasks are only structure. They need no manager of their own.

## What it reads and writes

| Reads | Writes |
|---|---|
| Workflow, phase and stage definitions | `workflow-execution.md` |
| Process handoffs, for task progress and results | A new handoff before each task starts |
| The person's approvals and answers | History entries when something changes |

Only the orchestrator writes `workflow-execution.md`. It never edits a handoff while its process is running.

## Example

Run `build-fe-feature` on the price sorting feature. The orchestrator creates `run-001` and sets the first stage as current. It creates the handoff for the first task and gives it to the executor. When the handoff is `completed`, it checks the criteria and moves to the next task. At the end of the phase it asks you to approve. After you approve, it starts the next phase.

## Rules

- A workflow execution has one orchestrator, and one session plays it.
- The orchestrator decides. The executor works.
- The detailed behavior is in [orchestrator.md](../../orchestrator.md). This doc only explains the idea.
