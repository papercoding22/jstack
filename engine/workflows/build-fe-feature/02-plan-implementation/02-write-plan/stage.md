---
id: "02-write-plan"
name: "Write Plan"
description: "Write the implementation plan and check it"
sequence: 2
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

The plan turns the spec and the code findings into work that can be coded and reviewed in small steps. Each work item satisfies named acceptance criteria and business rules, so nothing in the spec is left out. The plan chooses how to build. It does not change what to build.

## Goal

`implementation-plan.md` is complete, covers the whole spec and is ready for your approval.

## Inputs and outputs

| Type | Item | Description |
|---|---|---|
| Input | `01-define-feature/03-write-spec/feature-spec.md` | The approved spec |
| Input | `02-plan-implementation/01-explore-codebase/codebase-findings.md` | What the code shows |
| Output | `02-plan-implementation/02-write-plan/implementation-plan.md` | In the stage folder of the feature |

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
| `knownInformation` | `01-define-feature/03-write-spec/feature-spec.md` and `02-plan-implementation/01-explore-codebase/codebase-findings.md` |
| `template` | [implementation-plan.md](../../../../templates/workflow-outputs/implementation-plan.md) |
| `document` | `02-plan-implementation/02-write-plan/implementation-plan.md` |

### check-plan

| Name | Value |
|---|---|
| `document` | `02-plan-implementation/02-write-plan/implementation-plan.md` |
| `criteria` | Every section is present; every acceptance criterion and business rule is satisfied by at least one work item; every work item names its files, a size and what it depends on; work items are in an order that respects their dependencies; no work item is sized L; every file path exists in the repository or is marked new; every API need with `Contract: draft` has its plan set to `build on draft` and its own client work item, ordered before the work items that depend on it, and no other work item names its endpoint or response shape; risks and open questions are listed; no blocking question is open; every source in `01-define-feature/01-collect-inputs/feature-sources.md` still has its recorded version, and every passage with a fingerprint still has the same fingerprint, worked out the same way. For a changed source, name each passage marked `read` whose quote no longer appears, or whose fingerprint differs |
| `template` | [implementation-plan.md](../../../../templates/workflow-outputs/implementation-plan.md) |
| `checkResult` | Recorded in the Result of the process handoff |

## Rules

- Follow the patterns and reuse the code listed in `codebase-findings.md`. Add new code only when nothing fits.
- Give every item a source: a spec ID, a finding ID or an answer.
- Keep every section. If one does not apply, write why.
- Make each work item one reviewable change.
- For each API need with `Contract: draft`, plan one work item that adds its API client in one place, with mock data, before the work items that use it. Only that item knows the endpoint and the response shape. When the real contract comes, only that item changes.
- Do not change the spec. If the plan needs a spec change, stop and ask, as in [Explore Codebase](../01-explore-codebase/stage.md).
- Do not write code in the plan.

## Exit criteria

- [ ] `implementation-plan.md` has every section of the template.
- [ ] Every acceptance criterion and business rule is satisfied by at least one work item.
- [ ] Work items are ordered, sized and have files.
- [ ] Non-blocking questions and risks are listed.
