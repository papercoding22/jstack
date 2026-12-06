---
id: "02-plan-implementation"
name: "Plan Implementation"
description: "Turn the approved feature spec into a plan, work items and a test plan"
sequence: 2
status: draft
requiresApproval: true
---

# Plan Implementation

> Purpose: describe the second phase of the build-fe-feature workflow.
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

The phase reads the app's code, then writes an implementation plan with ordered work items and a test plan. A person approves all three before any code is written.

## Background Context

This is the second [phase](../../../docs/workflow-entities/phase.md) of [build-fe-feature](../workflow.md). It starts from the approved spec of [Define Feature](../01-define-feature/phase.md). Coding is a later phase and starts only from an approved plan. The repository is only read here.

## Goal

The feature is ready to code: you know where the change goes, in what order, and how each acceptance criterion will be checked.

## Inputs and outputs

Paths are relative to the feature folder, `project/<release>/<app>/<feature>/`. Each output is saved in the folder of the stage that produces it.

| Type | Item | Description |
|---|---|---|
| Input | `01-define-feature/03-write-spec/feature-spec.md` (required) | The approved spec from phase 1 |
| Input | `repos/<app-id>` (required) | The app's repository, cloned by you. `<app-id>` is the app folder name, such as `admin` |
| Output | `02-plan-implementation/01-explore-codebase/codebase-findings.md` | What the code shows, written from [the template](../../../templates/workflow-outputs/codebase-findings.md) |
| Output | `02-plan-implementation/01-explore-codebase/questions-to-send.md` | Open questions grouped by who answers them, written from [the template](../../../templates/workflow-outputs/questions-to-send.md) |
| Output | `02-plan-implementation/02-write-plan/implementation-plan.md` | The approach and the ordered work items, written from [the template](../../../templates/workflow-outputs/implementation-plan.md) |
| Output | `02-plan-implementation/03-plan-tests/test-plan.md` | How each acceptance criterion will be checked, written from [the template](../../../templates/workflow-outputs/test-plan.md) |

## Entry and exit criteria

**Entry (the phase can start when):**

- [ ] `feature-spec.md` is approved.
- [ ] The app's repository is cloned in `repos/<app-id>`.

**Exit (the phase is done when):**

- [ ] `codebase-findings.md` is complete, and no spec conflict is open.
- [ ] `implementation-plan.md` has every section of the template.
- [ ] Every acceptance criterion and business rule is satisfied by at least one work item.
- [ ] `test-plan.md` maps every acceptance criterion to at least one check.
- [ ] No blocking question is open. A question is blocking if its answer could change scope, behavior or acceptance criteria, unless a person agrees to defer it.
- [ ] A person has approved `implementation-plan.md` and `test-plan.md`.

## Stages

Stages run in order.

| Sequence | ID | Name | Description | Input | Output | Stage file |
|---|---|---|---|---|---|---|
| 1 | 01-explore-codebase | Explore Codebase | Read the code, answer the deferred questions and check the spec can be built | `feature-spec.md`, `repos/<app-id>` | `codebase-findings.md` | [stage.md](01-explore-codebase/stage.md) |
| 2 | 02-write-plan | Write Plan | Write the implementation plan and the ordered work items, then check it | `feature-spec.md`, `codebase-findings.md` | `implementation-plan.md` | [stage.md](02-write-plan/stage.md) |
| 3 | 03-plan-tests | Plan Tests | Map every acceptance criterion to a manual or automated check | `feature-spec.md`, `implementation-plan.md`, `codebase-findings.md` | `test-plan.md` | [stage.md](03-plan-tests/stage.md) |

If the code shows the spec cannot be built as written, the phase stops and asks you. See [Explore Codebase](01-explore-codebase/stage.md).

## Human approval

Required. The person reviews the implementation plan, the work items and the test plan. On approval, the agent sets `status: approved`, `approvedBy` and `approvedAt` in `implementation-plan.md` and `test-plan.md`. If changes are requested, the agent updates the files and asks for approval again. Coding does not start until they are approved.
