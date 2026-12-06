---
id: "02-plan-implementation"
name: "Plan Implementation"
description: "Turn the approved foundation spec into a plan, work items and a test plan"
sequence: 2
status: draft
requiresApproval: true
---

# Plan Implementation

> Purpose: describe the second phase of the build-ui-foundation workflow.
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

The phase writes an implementation plan with ordered work items, tokens first, then components, then migrations, and a test plan. A person approves both before any code is written.

## Background Context

This is the second [phase](../../../docs/workflow-entities/phase.md) of [build-ui-foundation](../workflow.md). It starts from the approved spec of [Define Foundation](../01-define-foundation/phase.md). The code was already read in phase 1, so this phase has no stage that explores the codebase. Coding is a later phase and starts only from an approved plan. The repository is only read here.

## Goal

The foundation is ready to code: you know where each piece goes, in what order, and how each acceptance criterion will be checked.

## Inputs and outputs

Paths are relative to the feature folder, `<feature-folder>`. Each output is saved in the folder of the stage that produces it.

| Type | Item | Description |
|---|---|---|
| Input | `01-define-foundation/03-write-spec/foundation-spec.md` (required) | The approved spec from phase 1 |
| Input | `01-define-foundation/02-analyze-and-clarify/codebase-findings.md` (required) | What the repository has today |
| Input | `<repo>` (required) | The app's repository, cloned by you |
| Output | `02-plan-implementation/01-write-plan/implementation-plan.md` | The approach and the ordered work items, written from [the template](../../../templates/workflow-outputs/implementation-plan.md) |
| Output | `02-plan-implementation/02-plan-tests/test-plan.md` | How each acceptance criterion will be checked, written from [the template](../../../templates/workflow-outputs/test-plan.md) |

## Entry and exit criteria

**Entry (the phase can start when):**

- [ ] `foundation-spec.md` is approved.
- [ ] The app's repository is cloned at `<repo>`.

**Exit (the phase is done when):**

- [ ] `implementation-plan.md` has every section of the template.
- [ ] Every acceptance criterion, token, component and usage marked "Migrate now" is satisfied by at least one work item.
- [ ] `test-plan.md` maps every acceptance criterion to at least one check.
- [ ] No blocking question is open. A question is blocking if its answer could change scope, the props, the tokens or acceptance criteria, unless a person agrees to defer it.
- [ ] A person has approved `implementation-plan.md` and `test-plan.md`.

## Stages

Stages run in order.

| Sequence | ID | Name | Description | Input | Output | Stage file |
|---|---|---|---|---|---|---|
| 1 | 01-write-plan | Write Plan | Write the implementation plan and the ordered work items, then check it | `foundation-spec.md`, `codebase-findings.md` | `implementation-plan.md` | [stage.md](01-write-plan/stage.md) |
| 2 | 02-plan-tests | Plan Tests | Map every acceptance criterion to a manual or automated check | `foundation-spec.md`, `implementation-plan.md`, `codebase-findings.md` | `test-plan.md` | [stage.md](02-plan-tests/stage.md) |

If the plan shows the spec cannot be built as written, the phase stops and asks you.

## Human approval

Required. The person reviews the implementation plan, the work items and the test plan. On approval, the agent sets `status: approved`, `approvedBy` and `approvedAt` in `implementation-plan.md` and `test-plan.md`. If changes are requested, the agent updates the files and asks for approval again. Coding does not start until they are approved.
