# Process

> Purpose: explain what a process is.
>
> Owner: Trung | Last reviewed: 2026-12-06

## Table of Contents

- [TL;DR](#tldr)
- [Background Context](#background-context)
- [What a process defines](#what-a-process-defines)
- [Entity properties](#entity-properties)
- [Process and task](#process-and-task)
- [Process execution and handoff](#process-execution-and-handoff)
- [Rules](#rules)
- [Delegation](#delegation)

## TL;DR

A process is a reusable set of steps that says how to do one kind of work. Any task in any workflow can use it.

## Background Context

A [workflow](workflow.md) is split into [phases](phase.md), then stages, then tasks. A task says what must be achieved. Each [task](task.md) is carried out by exactly one process, which has one or more steps.

## What a process defines

| Part | Question it answers |
|---|---|
| Inputs and outputs | What does it need and produce, by name? |
| Steps | What happens, in order? |
| Rules | What must always hold? |
| Acceptance criteria | How do we check the result? |

Each process lives in `processes/<process-id>.md`. Copy [the template](../../templates/workflow-entities/process.md) to create one.

Example: [clarify-gaps](../../processes/clarify-gaps.md) compares known information with a checklist and asks about what is missing.

## Entity properties

Think of `process` as a database table. Each process file is one row. The values are written in YAML at the top of the file.

| Property | Type | Required | Key | Meaning |
|---|---|---|---|---|
| `id` | string | yes | Primary key | Same as the file name |
| `name` | string | yes | | Readable name |
| `description` | string | yes | | One sentence about the process |
| `version` | integer, from 1 | yes | | Raise it when the definition changes |
| `status` | `draft`, `active`, `deprecated` | yes | | State of the definition, not of a run |
| `needsPerson` | boolean | yes | | Whether it asks a person questions |
| `changesCode` | boolean | yes | | Whether it changes code and commits. If true, the executor follows [its code rules](../../executor.md#when-the-process-changes-code) |
| `delegate` | boolean | yes | | Whether a sub-agent may run it instead of the main session. It must not need a person, and it should not change anything outside its outputs. See [Delegation](#delegation) |

Example row:

```yaml
id: "clarify-gaps"
name: "Clarify Gaps"
description: "Resolve missing or conflicting information by asking a person"
version: 1
status: draft
needsPerson: true
delegate: false
changesCode: false
```

Relationships: one process can be used by many tasks. Each task uses exactly one process.

## Delegation

A process with `delegate: true` may be run by a sub-agent. The reason is context: a process that reads a lot, such as `analyze-code`, can fill the main session before the later work starts. The sub-agent reads in its own context and leaves only a handoff and its outputs behind.

- The sub-agent plays only the executor of one task attempt. There is still one orchestrator.
- The sub-agent writes the handoff and the outputs itself. The orchestrator reads the handoff and checks it. The handoff stays the source of truth.
- A delegable process must not need a person, because a sub-agent cannot ask one.
- If the agent cannot start a sub-agent, the main session runs the process itself.

The rules are in [orchestrator.md](../../orchestrator.md#delegating-a-process) and [executor.md](../../executor.md#when-you-are-a-sub-agent).

## Process and task

The process says **how**. The task says **on what**, by giving a value for each input and output name.

| Process name | Value given by a feature task | Value a bug task could give |
|---|---|---|
| `knownInformation` | Feature sources and analysis results | Bug report and logs |
| `checklist` | Behavior, data and UI states | Steps to reproduce, expected result |
| `report` | `feature-discovery.md` | A bug summary |

So a process never names a feature, stage or output file.

## Process execution and handoff

A [process execution](process-execution.md) is one run of a process for one task. Its record is the process handoff: progress, step results, questions, decisions, errors, artifacts, summary and status. Both are one file, made from [the template](../../templates/workflow-entities/process-handoff.md).

The executor is the role that runs the steps and updates the handoff. A retry is a new execution with a new file. See [workflow execution](workflow-execution.md) for the run of a whole workflow.

## Rules

- A task uses exactly one process.
- The handoff is created before the first step and updated at every step.
- The handoff is the source of truth for the progress and results of the process.
- Finishing adds the result and keeps the history.
- A process does not decide which task runs next. The orchestrator does.
