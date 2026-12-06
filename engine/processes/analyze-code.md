---
id: "analyze-code"
name: "Analyze Code"
description: "Read the parts of a codebase that matter for a piece of work and record what they do"
version: 2
status: draft
needsPerson: false
delegate: true
---

# Analyze Code

> Purpose: define how to read the relevant parts of a codebase and record what they show.
>
> Owner: Trung | Last reviewed: 2026-12-06

## Table of Contents

- [TL;DR](#tldr)
- [Background Context](#background-context)
- [Inputs and outputs](#inputs-and-outputs)
- [Steps](#steps)
- [Rules](#rules)
- [Acceptance criteria](#acceptance-criteria)

## TL;DR

Find the code that relates to the focus, read it, and record each fact with its file path, plus the code that can be reused.

## Background Context

A plan made without reading the code repeats work or fights the existing patterns. Recording facts with file paths lets a person check them. This process records what the code shows. Asking about what it cannot answer is the job of [clarify-gaps](clarify-gaps.md).

## Inputs and outputs

The task gives a value for each name.

| Type | Name | Required | Description |
|---|---|---|---|
| Input | repo | yes | The repository to read: its path, branch and commit |
| Input | focus | yes | What to look for: screens, behaviors and data needs, with names |
| Input | purpose | yes | What the work is for, in one or two sentences |
| Input | lookFor | no | Topics to cover, such as routes, components, state, API client, styling, tests and patterns |
| Output | findings | yes | One row per fact: ID, area, finding and file path. Recorded in the process handoff |
| Output | reusable | yes | Code that can be reused: path, what it gives and why it fits. Recorded in the Result of the process handoff |

## Steps

Record the start and result of each step in the process handoff.

| ID | Step | Result |
|---|---|---|
| map | Find the entry points for `focus`, such as routes, screens and components, using search | List of files to read |
| read | Read those files. Follow imports only as far as the focus needs | Notes per file |
| patterns | Note how the code does things the work will repeat: naming, state, API calls, styling and tests | Patterns |
| record | Save `findings` and `reusable` in the handoff | `findings` and `reusable` |

## Rules

- Read only. Do not edit, run, install or build anything.
- Every finding names a file path, with lines when useful.
- One finding is one fact. Say "the code shows" for what is in the code, and "not found" for what could not be found.
- Do not guess behavior from names. If it needs running to know, record it as unknown.
- Read only code that relates to `focus`. If more seems needed, record it as not covered and say why. Do not read it.
- Do not copy large blocks of code into the handoff.
- Never ask a person. A later task asks questions. If you cannot go on, set the status to `waiting_for_input`, keep the question in the handoff and stop.

Example: "Product list table header cells are built by `ColumnHeader` (src/components/ColumnHeader.tsx, lines 12-40)."

## Acceptance criteria

- [ ] Every item in `focus` has a finding or is marked not found.
- [ ] Every finding has a file path.
- [ ] Code to reuse is listed, or "None found" is recorded.
- [ ] Nothing in the repository was changed.
