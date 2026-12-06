---
id: "01-review-code"
name: "Review Code"
description: "Review the whole branch and fix blocking findings"
sequence: 1
status: draft
requiresApproval: false
rounds: false
---

# Review Code

> Purpose: define stage 1 of the Review and Deliver phase.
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

The stage reviews the full diff against the spec, plan and test plan, records findings, and fixes the blocking ones with one commit each. The result is `code-review.md`.

## Background Context

Each work item was checked alone. A review of the whole diff finds what is only visible together: a criterion with no code, a file nobody planned, or a pattern the repository does not use. Only blocking findings are fixed here. Minor ones are listed for you to decide, so a review never turns into a rewrite.

## Goal

You know what is wrong with the branch, and nothing that blocks a reviewer is left.

## Inputs and outputs

| Type | Item | Description |
|---|---|---|
| Input | `01-define-feature/03-write-spec/feature-spec.md` | The approved spec |
| Input | `02-plan-implementation/02-write-plan/implementation-plan.md` | The approved plan |
| Input | `02-plan-implementation/03-plan-tests/test-plan.md` | The approved test plan |
| Input | `03-implement/02-implement-work-items/implementation-summary.md` | What was built |
| Input | `03-implement/01-prepare-workspace/workspace-setup.md` | The branch, check commands and baseline |
| Output | `04-deliver/01-review-code/code-review.md` | In the stage folder of the feature, written from [the template](../../../../templates/workflow-outputs/code-review.md) |
| Output | One commit for each blocking finding | On the feature branch in `repos/<app-id>` |

## Processes

Each task is carried out by exactly one process.

| ID | Name | Description | Depends on | Repeat for | Process | Role |
|---|---|---|---|---|---|---|
| review-changes | Review Changes | Review the whole diff and record findings | none | none | [review-changes](../../../../processes/review-changes.md) | none |
| fix-finding | Fix Finding | Fix one blocking finding, check it against the baseline and commit it | review-changes | Blocking findings in `04-deliver/01-review-code/code-review.md` | [fix-finding](../../../../processes/fix-finding.md) | senior-frontend |

## Process inputs and outputs

A process is reusable. The task gives it the context for this stage. For `fix-finding`, `<item-id>` is the finding the run is on, such as `F-1`.

### review-changes

| Name | Value |
|---|---|
| `repo` | `repos/<app-id>`, on the branch in `workspace-setup.md`, from the base commit in `workspace-setup.md` to the head |
| `spec` | `01-define-feature/03-write-spec/feature-spec.md` |
| `plan` | `02-plan-implementation/02-write-plan/implementation-plan.md` |
| `testPlan` | `02-plan-implementation/03-plan-tests/test-plan.md` |
| `summary` | `03-implement/02-implement-work-items/implementation-summary.md` |
| `findingsDocument` | `04-deliver/01-review-code/code-review.md`, created from [the template](../../../../templates/workflow-outputs/code-review.md) |
| `findings` | The Findings and Scope reviewed tables of `code-review.md`, and its TL;DR |

### fix-finding

| Name | Value |
|---|---|
| `repo` | `repos/<app-id>`, on the branch in `workspace-setup.md` |
| `finding` | The row of `<item-id>` in the Findings table of `code-review.md` |
| `commands` | The Check commands table of `workspace-setup.md` |
| `baseline` | The Baseline table of `workspace-setup.md` |
| `commitStyle` | The commit message convention in `02-plan-implementation/01-explore-codebase/codebase-findings.md`. If none is recorded, one short sentence in the imperative that says what the commit changes. The message never contains a finding ID, a work item ID, an acceptance criterion ID or the name of jstack, the engine, a workflow or an AI tool |
| `changes` | The Result of the process handoff |
| `checkResults` | The Result of the process handoff |
| `findingStatus` | The Status and Fixed in columns of the row of `<item-id>` in `code-review.md` |

## Rules

- The review changes nothing. Only `fix-finding` changes code, and only for a blocking finding.
- Minor findings stay in `code-review.md` with the status `open`. You decide later whether to fix or defer them.
- Findings are fixed one at a time, in the order of the table, one commit each. A failed fix gets a new attempt, up to 2 retries, then it asks you.
- Do not change the spec or the plan. If a finding shows they are wrong, stop and ask. If you agree to a change, follow the orchestrator rule for changing an approved output. See [orchestrator.md](../../../../orchestrator.md).
- Never push, amend, rebase or force anything.

## Exit criteria

- [ ] `code-review.md` has every section of the template.
- [ ] Every blocking finding is `fixed` with a commit, or you agreed to defer it.
- [ ] Every check is no worse than the baseline after the fixes.
- [ ] `code-review.md` has `status: complete`.
