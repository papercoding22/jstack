---
id: "02-plan-tests"
name: "Plan Tests"
description: "Map every acceptance criterion to a check"
sequence: 2
status: draft
requiresApproval: false
rounds: false
---

# Plan Tests

> Purpose: define stage 3 of the Plan Implementation phase.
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

The stage writes `test-plan.md`: for every acceptance criterion, the manual check or automated test that will show it passes. It then checks that nothing is left uncovered.

## Background Context

Acceptance criteria are only useful if each one can be checked. Planning the checks before coding shows which tests to write, where they go, and what has to be tried by hand. The stage uses the test tools the repository already has.

## Goal

Every acceptance criterion has at least one check, and `test-plan.md` is ready for your approval.

## Inputs and outputs

| Type | Item | Description |
|---|---|---|
| Input | `01-define-foundation/03-write-spec/foundation-spec.md` | The acceptance criteria |
| Input | `02-plan-implementation/01-write-plan/implementation-plan.md` | The work items and files |
| Input | `01-define-foundation/02-analyze-and-clarify/codebase-findings.md` | The test tools and folders of the repository |
| Output | `02-plan-implementation/02-plan-tests/test-plan.md` | In the stage folder of the feature |

## Processes

Each task is carried out by exactly one process.

| ID | Name | Description | Depends on | Repeat for | Process | Role |
|---|---|---|---|---|---|---|
| write-test-plan | Write Test Plan | Fill in [the template](../../../../templates/workflow-outputs/test-plan.md) with a check for every acceptance criterion | none | none | [write-document](../../../../processes/write-document.md) | senior-qa |
| check-test-plan | Check Test Plan | Check every criterion is covered and fix gaps | write-test-plan | none | [check-document](../../../../processes/check-document.md) | senior-qa |

## Process inputs and outputs

A process is reusable. The task gives it the context for this stage.

### write-test-plan

| Name | Value |
|---|---|
| `knownInformation` | `foundation-spec.md`, `implementation-plan.md` and `codebase-findings.md` |
| `template` | [test-plan.md](../../../../templates/workflow-outputs/test-plan.md) |
| `document` | `02-plan-implementation/02-plan-tests/test-plan.md` |

### check-test-plan

| Name | Value |
|---|---|
| `document` | `02-plan-implementation/02-plan-tests/test-plan.md` |
| `criteria` | Every section is present; every acceptance criterion has at least one check; every automated test names a level and a file path that follows the repository's test layout; every manual check has steps and an expected result; test data and setup are listed; anything not tested has a reason |
| `template` | [test-plan.md](../../../../templates/workflow-outputs/test-plan.md) |
| `checkResult` | Recorded in the Result of the process handoff |

## Rules

- Use the test tools and folders the repository already has. If it has none, record that as a risk and ask before adding any.
- Use an automated test where it is cheap and reliable. Use a manual check for what cannot be automated well, such as a screen reader.
- Give each check an ID and the acceptance criteria it covers.
- Check every variant and state of each component against its Figma snapshot in `01-define-foundation/01-collect-inputs/design-snapshots/`. Use a visual or story test if the repository has one. Otherwise it is a manual check, one for each component, that lists the variants and states to compare.
- Check each migrated usage on the screen that uses it: it looks the same as before, or as the spec says it should change.
- Check keyboard and focus behavior for each interactive component.
- Do not change the spec or the plan. If a criterion cannot be checked as written, stop and ask.

## Exit criteria

- [ ] `test-plan.md` has every section of the template.
- [ ] Every acceptance criterion is covered by at least one check.
- [ ] Non-blocking questions are listed.
