---
id: "run-checks"
name: "Run Checks"
description: "Run a list of commands in a repository and record the results, optionally compared with a baseline"
version: 1
status: draft
needsPerson: true
delegate: false
---

# Run Checks

> Purpose: define how to run a repository's checks and record what they show.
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

Run each given command, record pass or fail with a short summary, and compare with an earlier result if one is given. Ask a person when checks fail with nothing to compare against.

## Background Context

A failing check is only a problem if the work caused it. Recording the starting state, called a baseline, lets later checks be judged against it. Fixing code is not part of this process.

## Inputs and outputs

The task gives a value for each name.

| Type | Name | Required | Description |
|---|---|---|---|
| Input | repo | yes | The repository to run in |
| Input | commands | yes | The checks to run: a name and a command each, such as lint, type check and tests |
| Input | baseline | no | Earlier results to compare with |
| Output | results | yes | One row per command: pass or fail, number of failures and a short summary |
| Output | comparison | when `baseline` is given | One row per command: better, same or worse than the baseline |

## Steps

Record the start and result of each step in the process handoff.

| ID | Step | Result |
|---|---|---|
| run | Run each command in `commands`, in order | Raw outcome per command |
| record | Record pass or fail, the number of failures and a short summary for each. Do not paste full logs | `results` |
| compare | If `baseline` is given, compare each result with it | `comparison` |
| ask | If a check fails and there is no baseline, ask the person: continue and record it as existing, or stop. Wait | Decision |

## Rules

- Run only the commands given.
- Do not change code or configuration. Fixing is another task.
- Do not install dependencies unless the person agreed. If a command cannot run, record why.
- A result is "worse" if there are more failures than the baseline, or a check that passed now fails.
- Keep each summary short: the failing names and the first error.
- If the person leaves, set the status to `waiting_for_input` and keep the question in the handoff.

Example: "Type check: fail, 2 errors, `ProductTable.tsx` line 40 and 57. Baseline: pass. Result: worse."

## Acceptance criteria

- [ ] Every command was run or has a recorded reason.
- [ ] Every result has pass or fail and a short summary.
- [ ] Every result is compared with the baseline, if one was given.
- [ ] A failing check with no baseline was raised with the person.
- [ ] Nothing in the repository was changed.
