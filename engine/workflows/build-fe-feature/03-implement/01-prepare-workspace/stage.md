---
id: "01-prepare-workspace"
name: "Prepare Workspace"
description: "Create the branch and record the starting state of the checks"
sequence: 1
status: draft
requiresApproval: false
rounds: false
---

# Prepare Workspace

> Purpose: define stage 1 of the Implement phase.
>
> Owner: Trung | Last reviewed: 2026-12-06

## Table of Contents

- [TL;DR](#tldr)
- [Background Context](#background-context)
- [Goal](#goal)
- [Inputs and outputs](#inputs-and-outputs)
- [Processes](#processes)
- [Process inputs and outputs](#process-inputs-and-outputs)
- [Rules](#rules)
- [Exit criteria](#exit-criteria)

## TL;DR

The stage creates the feature branch and runs the repo's own checks once, before any change. The result is `workspace-setup.md`.

## Background Context

Later checks are judged against the starting state. A check that already fails is not caused by the new work. Recording it first keeps the work items from being blamed for it, and shows early if the repo is already broken.

## Goal

The work is on its own branch, and you know whether the repo's checks pass before anything changes.

## Inputs and outputs

| Type | Item | Description |
|---|---|---|
| Input | `02-plan-implementation/01-explore-codebase/codebase-findings.md` | The repo state and the check commands |
| Input | `repos/<app-id>` | The app's repository, cloned by you |
| Output | `03-implement/01-prepare-workspace/workspace-setup.md` | In the stage folder of the feature, written from [the template](../../../../templates/workflow-outputs/workspace-setup.md) |

## Processes

Each task is carried out by exactly one process.

| ID | Name | Description | Depends on | Repeat for | Process | Role |
|---|---|---|---|---|---|---|
| create-feature-branch | Create Feature Branch | Create the local branch for the feature | none | none | [create-branch](../../../../processes/create-branch.md) | none |
| record-baseline | Record Baseline | Run the repo checks once and record the results | create-feature-branch | none | [run-checks](../../../../processes/run-checks.md) | none |

## Process inputs and outputs

A process is reusable. The task gives it the context for this stage. The output is `03-implement/01-prepare-workspace/workspace-setup.md`, created from [the template](../../../../templates/workflow-outputs/workspace-setup.md). `create-feature-branch` creates it and fills the Branch table. `record-baseline` fills Check commands, Baseline, the TL;DR and Background Context.

### create-feature-branch

| Name | Value |
|---|---|
| `repo` | The Repository table of `codebase-findings.md`: `repos/<app-id>`, its branch and commit |
| `branchName` | `feature/<feature-id>` |
| `baseBranch` | The branch in the Repository table of `codebase-findings.md` |
| `branch` | The Branch table of `workspace-setup.md` |

### record-baseline

| Name | Value |
|---|---|
| `repo` | `repos/<app-id>`, on the new branch |
| `commands` | The findings with area `check command` in `codebase-findings.md`, copied into the Check commands table of `workspace-setup.md` |
| `results` | The Baseline table of `workspace-setup.md` |

## Rules

- Work only in `repos/<app-id>`. Create a local branch and nothing else in git. Never push.
- If `codebase-findings.md` records no check command, ask which commands to run. Record the answer in `workspace-setup.md` as "Answer: name, date".
- If a baseline check fails, ask whether to continue or stop. Record who decided.
- If the branch already exists, for example on a resumed run, reuse it only if a person agrees.
- Do not change code or install dependencies without asking.

## Exit criteria

- [ ] The branch exists locally and is checked out.
- [ ] Every check command and its baseline result is recorded.
- [ ] If a check fails, a person has decided how to proceed.
- [ ] `workspace-setup.md` is written and has `status: complete`.
