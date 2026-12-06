---
id: "03-write-spec"
name: "Write Spec"
description: "Write the feature spec and check it"
sequence: 3
status: draft
requiresApproval: false
rounds: false
---

# Write Spec

> Purpose: define stage 3 of the Define Feature phase.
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

The stage writes `feature-spec.md` from the discovery, then checks it against the phase exit criteria.

## Background Context

The spec is the agreement a person approves at the end of the [Define Feature phase](../phase.md). Planning starts from it, so it must not hold requirements that no source or answer supports.

## Goal

`feature-spec.md` is complete and ready for your approval.

## Inputs and outputs

| Type | Item | Description |
|---|---|---|
| Input | `01-define-feature/02-analyze-and-clarify/feature-discovery.md` | Findings and answers from stage 2 |
| Input | `01-define-feature/01-collect-inputs/feature-sources.md` | The sources the spec is based on |
| Output | `01-define-feature/03-write-spec/feature-spec.md` | In the stage folder of the feature |

## Processes

Each task is carried out by exactly one process.

| ID | Name | Description | Depends on | Repeat for | Process | Role |
|---|---|---|---|---|---|---|
| write-spec | Write Spec | Fill in [the template](../../../../templates/workflow-outputs/feature-spec.md) | none | none | [write-document](../../../../processes/write-document.md) | none |
| check-spec | Check Spec | Check the spec against the phase exit criteria and fix gaps | write-spec | none | [check-document](../../../../processes/check-document.md) | none |

## Process inputs and outputs

A process is reusable. The task gives it the context for this stage.

### write-spec

| Name | Value |
|---|---|
| `knownInformation` | `01-define-feature/02-analyze-and-clarify/feature-discovery.md` and `01-define-feature/01-collect-inputs/feature-sources.md` |
| `template` | [feature-spec.md](../../../../templates/workflow-outputs/feature-spec.md) |
| `document` | `01-define-feature/03-write-spec/feature-spec.md` |

### check-spec

| Name | Value |
|---|---|
| `document` | `01-define-feature/03-write-spec/feature-spec.md` |
| `criteria` | The exit criteria of the [phase](../phase.md), except approval: every section is present, each acceptance criterion can be checked as pass or fail, no blocking question is open and non-blocking questions are listed; every row in UI states and screens names at least one acceptance criterion; every row in Data and API needs has a Contract value, no row is `missing`, and every `draft` row names who approved it and has its block under Draft contracts; every source in `01-define-feature/01-collect-inputs/feature-sources.md` still has its recorded version, and every passage with a fingerprint still has the same fingerprint, worked out the same way. For a changed source, name each passage marked `read` whose quote no longer appears, or whose fingerprint differs |
| `template` | [feature-spec.md](../../../../templates/workflow-outputs/feature-spec.md) |
| `checkResult` | Recorded in the Result of the process handoff |

## Rules

- Give every item a source.
- Keep every section. If one does not apply, write why.
- Leave technical decisions to planning.
- Do not add requirements that no source or answer supports.
- Exception: a UI state the template needs but no source covers may be filled in if marked `Proposed`. The person confirms it at approval.

## Exit criteria

- [ ] `feature-spec.md` has every section of the template.
- [ ] Each acceptance criterion can be checked as pass or fail.
- [ ] Non-blocking questions are listed.
- [ ] Every data and API need is `agreed` or `draft`, and every `draft` names who approved it.
