# Executor

> Purpose: explain what the executor is and how it differs from the orchestrator.
>
> Owner: Trung | Last reviewed: 2026-12-06

## Table of Contents

- [TL;DR](#tldr)
- [Background Context](#background-context)
- [What it is](#what-it-is)
- [Why it is separate](#why-it-is-separate)
- [What it reads and writes](#what-it-reads-and-writes)
- [Example](#example)
- [Rules](#rules)

## TL;DR

The executor is the role that runs one process for one task. It does the work step by step and records every step in the task's process handoff. It never decides what runs next.

## Background Context

A [process](../workflow-entities/process.md) is a reusable list of steps. When a task runs, it becomes a [process execution](../workflow-entities/process-execution.md), and its record is the process handoff. The [orchestrator](orchestrator.md) creates the handoff and starts the task. The executor does the work in between.

At the MVP one agent session plays both roles and switches between them by following [executor.md](../../executor.md). A process marked `delegate: true` may instead be run by a sub-agent that plays only the executor. See [Delegation](../workflow-entities/process.md#delegation).

## What it is

Think of a worker with a job card. The card says what to do and where to write down what happened. The worker does the steps in order and writes each result on the card. The worker does not pick the next job.

The process handoff is that card. If the worker stops halfway, anyone can read it and continue.

## Why it is separate

- A process stays generic. The executor needs only the process and the task's values.
- Doing the work and deciding what is next are different jobs. Separate roles make each easy to check.
- The handoff holds all task progress, so a task can be resumed or retried without the orchestrator knowing how the work was done.

## What it reads and writes

| Reads | Writes |
|---|---|
| The process definition | Its own process handoff: steps, journal, findings, questions, decisions, errors, result |
| The task's input values | The task's output files, where the stage says |
| People's answers | Nothing in `workflow-execution.md` |

## Example

The task is to find gaps in the price sorting sources. The executor opens its handoff and runs `clarify-gaps`. It compares what is known with the checklist and writes the questions and proposed answers to the handoff. It sets `waiting_for_input` and asks you. After you answer, it records the answers, writes the report and sets `completed`. The orchestrator then reads the result.

## Rules

- The executor runs one process for one task attempt.
- Everything it learns or decides goes in the handoff, before it acts on it.
- The detailed behavior is in [executor.md](../../executor.md). This doc only explains the idea.
