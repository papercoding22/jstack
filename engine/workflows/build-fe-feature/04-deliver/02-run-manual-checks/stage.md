---
id: "02-run-manual-checks"
name: "Run Manual Checks"
description: "Guide you through each manual check and fix defects"
sequence: 2
status: draft
requiresApproval: false
rounds: false
---

# Run Manual Checks

> Purpose: define stage 2 of the Review and Deliver phase.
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

The stage runs each manual check of the test plan with you, one at a time. A failure is recorded, fixed with a new commit, and the check is repeated. The result is `manual-check-results.md`.

## Background Context

The agent cannot see the running app, so you are the one who judges these checks. The agent keeps the steps exact, writes down what you saw and fixes what you find. A check that still fails after 2 retries is raised with you.

## Goal

Every manual check of the test plan has a result that you gave, and any defect it showed is fixed.

## Inputs and outputs

| Type | Item | Description |
|---|---|---|
| Input | `02-plan-implementation/03-plan-tests/test-plan.md` | The manual checks and the test data and setup |
| Input | `03-implement/01-prepare-workspace/workspace-setup.md` | The branch, check commands and baseline |
| Input | `repos/<app-id>` | The repository, on the feature branch |
| Output | `04-deliver/02-run-manual-checks/manual-check-results.md` | In the stage folder of the feature, written from [the template](../../../../templates/workflow-outputs/manual-check-results.md) |
| Output | One commit for each fix | On the feature branch in `repos/<app-id>` |

## Processes

Each task is carried out by exactly one process.

| ID | Name | Description | Depends on | Repeat for | Process | Role |
|---|---|---|---|---|---|---|
| run-manual-check | Run Manual Check | Guide you through one manual check, record the result and fix a defect | none | Manual checks in `02-plan-implementation/03-plan-tests/test-plan.md` | [run-manual-check](../../../../processes/run-manual-check.md) | senior-qa |
| write-results | Write Results | Fill in [the template](../../../../templates/workflow-outputs/manual-check-results.md) from the handoffs | run-manual-check | none | [write-document](../../../../processes/write-document.md) | senior-qa |
| check-results | Check Results | Check the results are complete and fix gaps | write-results | none | [check-document](../../../../processes/check-document.md) | senior-qa |

## Process inputs and outputs

A process is reusable. The task gives it the context for this stage. For `run-manual-check`, `<item-id>` is the manual check the run is on, such as `TM-1`.

### run-manual-check

| Name | Value |
|---|---|
| `check` | The row of `<item-id>` in the Manual checks table of `test-plan.md` |
| `setup` | The Test data and setup table of `test-plan.md` |
| `repo` | `repos/<app-id>`, on the branch in `workspace-setup.md` |
| `commands` | The Check commands table of `workspace-setup.md` |
| `baseline` | The Baseline table of `workspace-setup.md` |
| `commitStyle` | The commit message convention in `02-plan-implementation/01-explore-codebase/codebase-findings.md`. If none is recorded, one short sentence in the imperative that says what the commit changes. The message never contains a check ID, a work item ID, an acceptance criterion ID or the name of jstack, the engine, a workflow or an AI tool |
| `result` | The Result of the process handoff |
| `changes` | The Result of the process handoff |

### write-results

| Name | Value |
|---|---|
| `knownInformation` | The process handoffs of `run-manual-check`, the Manual checks table of `test-plan.md` and the commits of the fixes (read only) |
| `template` | [manual-check-results.md](../../../../templates/workflow-outputs/manual-check-results.md) |
| `document` | `04-deliver/02-run-manual-checks/manual-check-results.md` |

### check-results

| Name | Value |
|---|---|
| `document` | `04-deliver/02-run-manual-checks/manual-check-results.md` |
| `criteria` | Every section is present; every manual check of the test plan has a row; every result is the person's own answer; every failure has a defect row; every defect is fixed with a commit, or deferred with who agreed |
| `template` | [manual-check-results.md](../../../../templates/workflow-outputs/manual-check-results.md) |
| `checkResult` | Recorded in the Result of the process handoff |

## Rules

- Checks run one at a time, in the order of the test plan. Never mark a check passed without your answer.
- A check is repeated in full after a fix. A check still failing after 2 retries is raised with you: fix it your way, or defer it.
- A deferred check is recorded as `deferred` with who agreed. It appears in the pull request text under "Not done or not checked".
- If there are no manual checks in the test plan, the stage completes with zero items. The results file then says "None."
- Never push, amend, rebase or force anything.

## Exit criteria

- [ ] Every manual check has a final result: pass, or deferred with who agreed.
- [ ] Every defect is fixed with a commit, or deferred with who agreed.
- [ ] Every check is no worse than the baseline after the fixes.
- [ ] `manual-check-results.md` has `status: complete`.
