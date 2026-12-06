---
id: "01-explore-codebase"
name: "Explore Codebase"
description: "Read the code and check the spec can be built"
sequence: 1
status: draft
requiresApproval: false
rounds: false
---

# Explore Codebase

> Purpose: define stage 1 of the Plan Implementation phase.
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

The stage checks the app's repository, reads the code for the affected screens, and answers the questions the spec deferred. The result is `codebase-findings.md`.

## Background Context

The spec says what to build. The code decides how easy that is. Some questions, such as "can the API already sort by price?", were deferred in phase 1 because only the code can answer them. The stage answers them from the code first and asks you only what the code cannot answer. The repository is read only.

## Goal

You know what the code offers, and every part of the spec can be built as written, or you have decided what to do about it.

## Inputs and outputs

| Type | Item | Description |
|---|---|---|
| Input | `01-define-feature/03-write-spec/feature-spec.md` | The approved spec |
| Input | `<repo>` | The app's repository, cloned by you |
| Output | `02-plan-implementation/01-explore-codebase/codebase-findings.md` | In the stage folder of the feature, written from [the template](../../../../templates/workflow-outputs/codebase-findings.md) |
| Output | `02-plan-implementation/01-explore-codebase/questions-to-send.md` | The open questions, grouped by who answers them, ready for you to send |

## Processes

Each task is carried out by exactly one process.

| ID | Name | Description | Depends on | Repeat for | Process | Role |
|---|---|---|---|---|---|---|
| find-repo | Find Repo | Check the app's repository is available and record its branch and commit | none | none | [find-repo](../../../../processes/find-repo.md) | none |
| analyze-code | Analyze Code | Read the code for the affected screens: components, state, API client and patterns | find-repo | none | [analyze-code](../../../../processes/analyze-code.md) | none |
| clarify-spec-fit | Clarify Spec Fit | Answer the deferred questions from the code, then ask about what the code cannot answer | analyze-code | none | [clarify-gaps](../../../../processes/clarify-gaps.md) | tech-lead |

## Process inputs and outputs

A process is reusable. The task gives it the context for this stage. The output is `02-plan-implementation/01-explore-codebase/codebase-findings.md`, created from [the template](../../../../templates/workflow-outputs/codebase-findings.md). `find-repo` creates it and fills the Repository table. `analyze-code` fills Findings and Reusable code. `clarify-spec-fit` fills Spec fit, Questions and answers, Coverage, the TL;DR and Background Context.

### find-repo

| Name | Value |
|---|---|
| `repoPath` | `<repo>`, from the run header |
| `expectedBranch` | The branch you name, if any |
| `repo` | The Repository table of `codebase-findings.md` |

### analyze-code

| Name | Value |
|---|---|
| `repo` | The result of `find-repo` |
| `focus` | The `affectedScreens` of `feature-spec.md`, every business rule (BR) and data and API need (API) in it, and the Figma components in the `.xml` files of `01-define-feature/01-collect-inputs/design-snapshots/` |
| `purpose` | Plan the implementation of the approved feature spec |
| `lookFor` | Routes and screens, components, state handling, API client and endpoints, styling, existing tests, the commands that run lint, type check and tests (area `check command`), naming and file patterns, the commit message convention, the repository component for each Figma component, and the repository's theme or design tokens compared with the Figma tokens. If the team uses Code Connect, start from Figma `get_code_connect_map`. Otherwise match the component names in the `.xml` files with the repository. Get the Figma tokens with `get_variable_defs`. Before any other Figma call, call `create_session` with the file key, as the Figma server instructions say |
| `findings` | The Findings table of `codebase-findings.md` |
| `reusable` | The Reusable code and Component map tables of `codebase-findings.md` |

### clarify-spec-fit

| Name | Value |
|---|---|
| `knownInformation` | `feature-spec.md`, and the results of `find-repo` and `analyze-code` |
| `checklist` | Each question the spec left open or deferred, such as API-1; for each business rule and acceptance criterion, can it be built as written with this code; data and API needs; the test tools and folders the repo has |
| `answerers` | Product owner: scope, behavior and business rules. Designer: UI states, layout and text. Backend: fields and endpoints. You: technical questions and everything else |
| `answers` | Recorded in the process handoff |
| `messages` | `02-plan-implementation/01-explore-codebase/questions-to-send.md`, using [the template](../../../../templates/workflow-outputs/questions-to-send.md) |
| `report` | `02-plan-implementation/01-explore-codebase/codebase-findings.md`, using [the template](../../../../templates/workflow-outputs/codebase-findings.md) |

## Rules

- Read only `<repo>` and the files of this feature. Never change the repository.
- If the repository is missing, ask you to clone it. Do not clone it.
- `analyze-code` is run by a sub-agent when the agent can start one, so the code reading stays out of the main session. See [Delegating a process](../../../../orchestrator.md#delegating-a-process).
- Code first: answer a deferred question from the code before asking. Ask only what the code cannot answer.
- An API need with `Contract: draft` is settled for this run. Do not ask Backend about it again. Record how the repository calls similar endpoints and where its mock data lives, if it has any.
- Give a proposed answer, with its code evidence, and a reason with each question. It counts only after a person approves or changes it. No reply or a skip is not approval.
- If the code shows the spec cannot be built as written, record a spec conflict, mark it blocking, stop and ask. Do not plan around it.
- If you agree to change the spec, follow the orchestrator rule for changing an approved output. See [orchestrator.md](../../../../orchestrator.md).

## Exit criteria

- [ ] The repository state is recorded.
- [ ] Every item in the focus has a finding or is marked not found.
- [ ] Every question deferred in the spec is answered, or deferred again by a person.
- [ ] No spec conflict is open.
- [ ] `codebase-findings.md` is written and has `status: complete`.
