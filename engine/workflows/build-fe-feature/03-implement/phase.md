---
id: "03-implement"
name: "Implement"
description: "Code the approved work items on a branch, each tested, checked and committed"
sequence: 3
status: draft
requiresApproval: true
---

# Implement

> Purpose: describe the third phase of the build-fe-feature workflow.
>
> Owner: Trung | Last reviewed: 2026-12-06

## Table of Contents

- [TL;DR](#tldr)
- [Background Context](#background-context)
- [Goal](#goal)
- [Inputs and outputs](#inputs-and-outputs)
- [Entry and exit criteria](#entry-and-exit-criteria)
- [Stages](#stages)
- [Human approval](#human-approval)

## TL;DR

The phase creates a branch, records the starting state of the repo's checks, then codes the work items one at a time. Each item is tested, checked against the starting state and committed locally. A person reviews the result before the next phase.

## Background Context

This is the third [phase](../../../docs/workflow-entities/phase.md) of [build-fe-feature](../workflow.md). It starts from the approved plan and test plan of [Plan Implementation](../02-plan-implementation/phase.md). It is the first phase that changes the repository, so it works on its own branch and never pushes. Final checks and the pull request are later phases.

## Goal

Every work item in the approved plan is coded on a branch, with its automated tests, and is no worse than the starting state of the repo checks.

## Inputs and outputs

Paths are relative to the feature folder, `project/<release>/<app>/<feature>/`. Each output is saved in the folder of the stage that produces it.

| Type | Item | Description |
|---|---|---|
| Input | `02-plan-implementation/02-write-plan/implementation-plan.md` (required) | The approved plan and its work items |
| Input | `02-plan-implementation/03-plan-tests/test-plan.md` (required) | The approved test plan |
| Input | `02-plan-implementation/01-explore-codebase/codebase-findings.md` (required) | The repo state, check commands and conventions |
| Input | `repos/<app-id>` (required) | The app's repository, cloned by you |
| Output | `03-implement/01-prepare-workspace/workspace-setup.md` | The branch and the starting state of the checks, written from [the template](../../../templates/workflow-outputs/workspace-setup.md) |
| Output | `03-implement/02-implement-work-items/implementation-summary.md` | What was built and how it was checked, written from [the template](../../../templates/workflow-outputs/implementation-summary.md) |
| Output | Branch `feature/<feature-id>` in `repos/<app-id>` | One local commit for each work item. Nothing is pushed |

## Entry and exit criteria

**Entry (the phase can start when):**

- [ ] `implementation-plan.md` and `test-plan.md` are approved.
- [ ] The app's repository is cloned in `repos/<app-id>`.

**Exit (the phase is done when):**

- [ ] The branch exists and has one commit for each work item.
- [ ] Every work item is done: its code matches the plan, its tests pass and its checks are no worse than the baseline.
- [ ] `implementation-summary.md` has every section of the template and lists every difference from the plan.
- [ ] No blocking question is open. A question is blocking if its answer could change scope, behavior or acceptance criteria, unless a person agrees to defer it.
- [ ] A person has approved `implementation-summary.md`.

## Stages

Stages run in order.

| Sequence | ID | Name | Description | Input | Output | Stage file |
|---|---|---|---|---|---|---|
| 1 | 01-prepare-workspace | Prepare Workspace | Create the branch and record the starting state of the checks | `codebase-findings.md`, `repos/<app-id>` | `workspace-setup.md` | [stage.md](01-prepare-workspace/stage.md) |
| 2 | 02-implement-work-items | Implement Work Items | Code each work item with its tests, then summarize and check the result | `implementation-plan.md`, `test-plan.md`, `workspace-setup.md` | `implementation-summary.md` | [stage.md](02-implement-work-items/stage.md) |

The code is the main result, and it lives in the repository. The summary is how you review it.

## Human approval

Required. The person reviews `implementation-summary.md` and the commits on the branch. On approval, the agent sets `status: approved`, `approvedBy` and `approvedAt` in `implementation-summary.md`. If changes are requested, the agent makes them as new commits, updates the summary and asks for approval again. The next phase does not start until it is approved.
