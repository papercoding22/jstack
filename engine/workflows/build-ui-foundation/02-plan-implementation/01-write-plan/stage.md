---
id: "01-write-plan"
name: "Write Plan"
description: "Write the implementation plan and check it"
sequence: 1
status: draft
requiresApproval: false
rounds: false
---

# Write Plan

> Purpose: define stage 2 of the Plan Implementation phase.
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

The stage writes `implementation-plan.md`: the approach, the files to change and the ordered work items. It then checks that the plan covers the whole spec.

## Background Context

The plan turns the spec and the code findings into work that can be coded and reviewed in small steps. Each work item satisfies named acceptance criteria and spec items (tokens, components and usages), so nothing in the spec is left out. Tokens come first, because components use them, and migrations come last, because they use the components. The plan chooses how to build. It does not change what to build.

## Goal

`implementation-plan.md` is complete, covers the whole spec and is ready for your approval.

## Inputs and outputs

| Type | Item | Description |
|---|---|---|
| Input | `01-define-foundation/03-write-spec/foundation-spec.md` | The approved spec |
| Input | `01-define-foundation/02-analyze-and-clarify/codebase-findings.md` | What the code shows |
| Output | `02-plan-implementation/01-write-plan/implementation-plan.md` | In the stage folder of the feature |

## Processes

Each task is carried out by exactly one process.

| ID | Name | Description | Depends on | Repeat for | Process | Role |
|---|---|---|---|---|---|---|
| write-plan | Write Plan | Fill in [the template](../../../../templates/workflow-outputs/implementation-plan.md) from the spec and the findings | none | none | [write-document](../../../../processes/write-document.md) | tech-lead |
| check-plan | Check Plan | Check the plan covers the spec and fix gaps | write-plan | none | [check-document](../../../../processes/check-document.md) | none |

## Process inputs and outputs

A process is reusable. The task gives it the context for this stage.

### write-plan

| Name | Value |
|---|---|
| `knownInformation` | `01-define-foundation/03-write-spec/foundation-spec.md` and `01-define-foundation/02-analyze-and-clarify/codebase-findings.md` |
| `template` | [implementation-plan.md](../../../../templates/workflow-outputs/implementation-plan.md) |
| `document` | `02-plan-implementation/01-write-plan/implementation-plan.md` |

### check-plan

| Name | Value |
|---|---|
| `document` | `02-plan-implementation/01-write-plan/implementation-plan.md` |
| `criteria` | Every section is present; every acceptance criterion, token, component and usage marked "Migrate now" is satisfied by at least one work item; token work items come before the component work items that use them, and migration work items come after the components they move to; every work item names its files, a size and what it depends on; work items are in an order that respects their dependencies; no work item is sized L; every file path exists in the repository or is marked new; risks and open questions are listed; no blocking question is open; every source in `01-define-foundation/01-collect-inputs/feature-sources.md` still has its recorded version, and every passage with a fingerprint still has the same fingerprint, worked out the same way. For a changed source, name each passage marked `read` whose quote no longer appears, or whose fingerprint differs |
| `template` | [implementation-plan.md](../../../../templates/workflow-outputs/implementation-plan.md) |
| `checkResult` | Recorded in the Result of the process handoff |

## Rules

- Follow the patterns and reuse the code listed in `codebase-findings.md`. Add new code only when nothing fits.
- Give every item a source: a spec ID, a finding ID or an answer.
- Keep every section. If one does not apply, write why.
- Make each work item one reviewable change.
- Order the work as tokens, then components and layouts, then migrations of existing usages. A migration work item moves usages of one old component or raw value, so a reviewer can check it alone.
- If the repository has component docs or stories, such as Storybook, each component work item adds or updates the story for every variant and state.
- An old component that every usage moved away from is deleted in the last migration work item. One that still has usages stays, and its remaining usages are listed as a risk.
- Do not change the spec. If the plan needs a spec change, stop and ask. If you agree to a change, follow the orchestrator rule for changing an approved output. See [orchestrator.md](../../../../orchestrator.md).
- Do not write code in the plan.

## Exit criteria

- [ ] `implementation-plan.md` has every section of the template.
- [ ] Every acceptance criterion, token, component and usage marked "Migrate now" is satisfied by at least one work item.
- [ ] Work items are ordered, sized and have files.
- [ ] Non-blocking questions and risks are listed.
