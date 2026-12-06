---
id: "02-implement-work-items"
name: "Implement Work Items"
description: "Code each work item, then summarize and check the result"
sequence: 2
status: draft
requiresApproval: false
rounds: false
---

# Implement Work Items

> Purpose: define stage 2 of the Implement phase.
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

The stage codes the work items in plan order, each with its tests and checks and one commit. It then writes and checks `implementation-summary.md`.

## Background Context

The plan has an ordered list of small work items. The stage runs one task once for each item, so every item has its own handoff, retries and status. An item that fails its checks gets a new attempt, up to 2 retries, then you decide. The commits stay local. You push and open the pull request later.

## Goal

Every work item is coded, tested, checked and committed, and you have a summary to review.

## Inputs and outputs

| Type | Item | Description |
|---|---|---|
| Input | `02-plan-implementation/01-write-plan/implementation-plan.md` | The approved plan and its work items |
| Input | `02-plan-implementation/02-plan-tests/test-plan.md` | The approved test plan |
| Input | `03-implement/01-prepare-workspace/workspace-setup.md` | The branch, the check commands and the baseline |
| Output | `03-implement/02-implement-work-items/implementation-summary.md` | In the stage folder of the feature, written from [the template](../../../../templates/workflow-outputs/implementation-summary.md) |
| Output | One commit for each work item | On the feature branch in `<repo>` |

## Processes

Each task is carried out by exactly one process.

| ID | Name | Description | Depends on | Repeat for | Process | Role |
|---|---|---|---|---|---|---|
| implement-work-item | Implement Work Item | Code one work item, test it, check it against the baseline and commit it | none | Work items in `02-plan-implementation/01-write-plan/implementation-plan.md` | [implement-work-item](../../../../processes/implement-work-item.md) | senior-frontend |
| write-summary | Write Summary | Fill in [the template](../../../../templates/workflow-outputs/implementation-summary.md) from the handoffs and the commits | implement-work-item | none | [write-document](../../../../processes/write-document.md) | none |
| check-summary | Check Summary | Check the summary is complete and fix gaps | write-summary | none | [check-document](../../../../processes/check-document.md) | none |

## Process inputs and outputs

A process is reusable. The task gives it the context for this stage. For `implement-work-item`, `<item-id>` is the work item the run is on, such as `WI-1`.

### implement-work-item

| Name | Value |
|---|---|
| `repo` | `<repo>`, on the branch in `workspace-setup.md` |
| `workItem` | The row of `<item-id>` in the Work items table of `implementation-plan.md`. For a change to the UI, also the Figma frames of the UI states that its acceptance criteria check, from the UI states and screens table of `foundation-spec.md`. Read each frame with Figma `get_design_context`, after loading the Figma design-to-code skill. Use the components in the Component map of `codebase-findings.md`. Before any other Figma call, call `create_session` with the file key, as the Figma server instructions say |
| `plan` | `02-plan-implementation/01-write-plan/implementation-plan.md` |
| `tests` | The rows of the Automated tests table in `test-plan.md` whose Covers column lists an acceptance criterion in the Satisfies column of the work item |
| `commands` | The Check commands table of `workspace-setup.md` |
| `baseline` | The Baseline table of `workspace-setup.md` |
| `commitStyle` | The commit message convention in `codebase-findings.md`. If none is recorded, one short sentence in the imperative that says what the commit changes. The message never contains a work item ID, an acceptance criterion ID or the name of jstack, the engine, a workflow or an AI tool |
| `changes` | The Result of the process handoff |
| `checkResults` | The Result of the process handoff |

### write-summary

| Name | Value |
|---|---|
| `knownInformation` | The process handoffs of `implement-work-item`, the commits on the branch (read only), `implementation-plan.md`, `test-plan.md` and `workspace-setup.md` |
| `template` | [implementation-summary.md](../../../../templates/workflow-outputs/implementation-summary.md) |
| `document` | `03-implement/02-implement-work-items/implementation-summary.md` |

### check-summary

| Name | Value |
|---|---|
| `document` | `03-implement/02-implement-work-items/implementation-summary.md` |
| `criteria` | Every section is present; every work item has a row with its commit, files, tests and check result; the number of commits equals the number of work items; no check is worse than the baseline unless a person agreed; every acceptance criterion has a result; every difference from the plan names who agreed; the manual checks from the test plan are listed |
| `template` | [implementation-summary.md](../../../../templates/workflow-outputs/implementation-summary.md) |
| `checkResult` | Recorded in the Result of the process handoff |

## Rules

- Items run one at a time, in the order of the Work items table. An item starts when the items it depends on are complete.
- One commit for each work item. Never push, amend, rebase or force anything.
- Do not change the spec or the plan. If an item cannot be done as planned, stop and ask. If you agree to a change, follow the orchestrator rule for changing an approved output. See [orchestrator.md](../../../../orchestrator.md).
- A failed item gets a new attempt, up to 2 retries. After that, ask you.
- Components read colors, sizes and spacing from the tokens in the spec. Never write a raw value a token covers.
- No feature logic in a foundation piece: no API calls and no business rules.
- Write only the automated tests in the test plan. Manual checks are listed in the summary and done later.

## Exit criteria

- [ ] Every work item is complete and has one commit.
- [ ] Every check is no worse than the baseline, or a person agreed to the difference.
- [ ] `implementation-summary.md` has every section of the template.
- [ ] Every difference from the plan is listed with who agreed.
