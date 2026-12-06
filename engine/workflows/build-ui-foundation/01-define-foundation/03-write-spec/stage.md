---
id: "03-write-spec"
name: "Write Spec"
description: "Write the foundation spec and check it"
sequence: 3
status: draft
requiresApproval: false
rounds: false
---

# Write Spec

> Purpose: define stage 3 of the Define Foundation phase.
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

The stage writes `foundation-spec.md` from the discovery and the code findings, then checks it against the phase exit criteria.

## Background Context

The spec is the agreement a person approves at the end of the [Define Foundation phase](../phase.md). Planning starts from it, so it must not hold tokens, props or states that no source or answer supports.

## Goal

`foundation-spec.md` is complete and ready for your approval.

## Inputs and outputs

| Type | Item | Description |
|---|---|---|
| Input | `01-define-foundation/02-analyze-and-clarify/foundation-discovery.md` | Findings and answers from stage 2 |
| Input | `01-define-foundation/02-analyze-and-clarify/codebase-findings.md` | What the repository has today |
| Input | `01-define-foundation/01-collect-inputs/feature-sources.md` | The sources the spec is based on |
| Output | `01-define-foundation/03-write-spec/foundation-spec.md` | In the stage folder of the feature |

## Processes

Each task is carried out by exactly one process.

| ID | Name | Description | Depends on | Repeat for | Process | Role |
|---|---|---|---|---|---|---|
| write-spec | Write Spec | Fill in [the template](../../../../templates/workflow-outputs/foundation-spec.md) | none | none | [write-document](../../../../processes/write-document.md) | senior-frontend |
| check-spec | Check Spec | Check the spec against the phase exit criteria and fix gaps | write-spec | none | [check-document](../../../../processes/check-document.md) | none |

## Process inputs and outputs

A process is reusable. The task gives it the context for this stage.

### write-spec

| Name | Value |
|---|---|
| `knownInformation` | `01-define-foundation/02-analyze-and-clarify/foundation-discovery.md`, `01-define-foundation/02-analyze-and-clarify/codebase-findings.md` and `01-define-foundation/01-collect-inputs/feature-sources.md` |
| `template` | [foundation-spec.md](../../../../templates/workflow-outputs/foundation-spec.md) |
| `document` | `01-define-foundation/03-write-spec/foundation-spec.md` |

### check-spec

| Name | Value |
|---|---|
| `document` | `01-define-foundation/03-write-spec/foundation-spec.md` |
| `criteria` | The exit criteria of the [phase](../phase.md), except approval: every section is present, each acceptance criterion can be checked as pass or fail, no blocking question is open and non-blocking questions are listed; every component has a details section; every Figma property of a component in scope maps to a prop or is out of scope with a reason; every state names the tokens it uses, and every token it names is in Design tokens; every component, token and usage marked "Migrate now" is checked by at least one acceptance criterion; every "Exists in code" value and every usage names a finding ID from `codebase-findings.md`; every source in `01-define-foundation/01-collect-inputs/feature-sources.md` still has its recorded version, and every passage with a fingerprint still has the same fingerprint, worked out the same way. For a changed source, name each passage marked `read` whose quote no longer appears, or whose fingerprint differs |
| `template` | [foundation-spec.md](../../../../templates/workflow-outputs/foundation-spec.md) |
| `checkResult` | Recorded in the Result of the process handoff |

## Rules

- Give every item a source.
- Keep every section. If one does not apply, write why.
- Leave the file layout and the order of work to planning.
- Do not add tokens, props or states that no source or answer supports.
- Exception: a state or an accessibility rule the template needs but no source covers may be filled in if marked `Proposed`. The person confirms it at approval.
- Foundation pieces hold no feature logic: no API calls and no business rules. A need for either belongs to a feature.

## Exit criteria

- [ ] `foundation-spec.md` has every section of the template.
- [ ] Each acceptance criterion can be checked as pass or fail.
- [ ] Every component, token and usage marked "Migrate now" is checked by at least one acceptance criterion.
- [ ] Non-blocking questions are listed.
