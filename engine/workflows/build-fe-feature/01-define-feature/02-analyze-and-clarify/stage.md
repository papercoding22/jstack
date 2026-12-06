---
id: "02-analyze-and-clarify"
name: "Analyze and Clarify"
description: "Read the focused sources and resolve gaps"
sequence: 2
status: draft
requiresApproval: false
rounds: false
---

# Analyze and Clarify

> Purpose: define stage 2 of the Define Feature phase.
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

The stage reads the focused sources, then asks about gaps, giving a proposed answer with each question. The result is `feature-discovery.md`.

## Background Context

It runs after the focus is confirmed in [Collect Inputs](../01-collect-inputs/stage.md). `analyze-requirement` and `analyze-design` do not depend on each other. `clarify-gaps` runs when both are done.

## Goal

The requirement and design are understood, and no blocking question is open.

## Inputs and outputs

| Type | Item | Description |
|---|---|---|
| Input | `01-define-feature/01-collect-inputs/feature-sources.md` | The confirmed focus |
| Output | `01-define-feature/02-analyze-and-clarify/feature-discovery.md` | In the stage folder of the feature, combined from the handoffs using [the template](../../../../templates/workflow-outputs/feature-discovery.md) |
| Output | Findings | Recorded in the process handoffs, each with its source |
| Output | Questions and answers | Recorded in the process handoffs |
| Output | `01-define-feature/02-analyze-and-clarify/questions-to-send.md` | The open questions, grouped by who answers them, ready for you to send |

## Processes

Each task is carried out by exactly one process.

| ID | Name | Description | Depends on | Repeat for | Process | Role |
|---|---|---|---|---|---|---|
| analyze-requirement | Analyze Requirement | Read the focused documents and tickets | none | none | [analyze-requirement](../../../../processes/analyze-requirement.md) | none |
| analyze-design | Analyze Design | Read the focused Figma frames: screens, states and components | none | none | [analyze-design](../../../../processes/analyze-design.md) | none |
| clarify-gaps | Clarify Gaps | Ask about missing or conflicting information | analyze-requirement, analyze-design | none | [clarify-gaps](../../../../processes/clarify-gaps.md) | none |

## Process inputs and outputs

A process is reusable. The task gives it the context for this stage.

### analyze-requirement

| Name | Value |
|---|---|
| `documents` | The written-source passages marked `read` in the Focus table of `01-define-feature/01-collect-inputs/feature-sources.md`: notes, tickets, documents and API docs |
| `purpose` | Build the feature this folder is for, as named in `notes.md`, the ticket or the spec |
| `areas` | Goal, scope, user flow, business rule, data and API, non-functional |
| `findings` | Recorded in the process handoff |

### analyze-design

| Name | Value |
|---|---|
| `designs` | The design passages marked `read` in the Focus table of `01-define-feature/01-collect-inputs/feature-sources.md`. Read each frame from its saved snapshot in `01-define-feature/01-collect-inputs/design-snapshots/`: the `.png` to see it, and the `.xml` for its components and layer names. For the design tokens a frame uses, call Figma `get_variable_defs`. Before any other Figma call, call `create_session` with the file key, as the Figma server instructions say |
| `purpose` | Build the feature this folder is for, as named in `notes.md`, the ticket or the spec |
| `states` | Default, loading, empty, error, success |
| `screens` | Recorded in the Result of the process handoff |
| `findings` | Recorded in the process handoff |

### clarify-gaps

| Name | Value |
|---|---|
| `knownInformation` | `01-define-feature/01-collect-inputs/feature-sources.md` and the results of `analyze-requirement` and `analyze-design` |
| `checklist` | Scope; users and permissions; behavior and default; control; missing, equal, very large or invalid data; pagination, search, filters and ordering; remembered state; loading, empty, error and success states; backend fields and endpoints, and whether the backend has given the contract (request and response shape) for each; performance, accessibility, languages and analytics; for each screen and state, whether the spec and the design agree, written as one row of Screens and states; every finding about a user flow or business rule linked to a screen and state, or marked "no UI" |
| `answerers` | Product owner: scope, behavior and business rules. Designer: UI states, layout and text. Backend: fields and endpoints. You: technical questions and everything else |
| `answers` | Recorded in the process handoff |
| `messages` | `01-define-feature/02-analyze-and-clarify/questions-to-send.md`, using [the template](../../../../templates/workflow-outputs/questions-to-send.md) |
| `report` | `01-define-feature/02-analyze-and-clarify/feature-discovery.md`, using [the template](../../../../templates/workflow-outputs/feature-discovery.md) |

## Rules

- Read only what `feature-sources.md` lists.
- The analyze tasks read only what the focus lists. Anything else they would need is recorded as "not covered", with the reason. `clarify-gaps` treats each one as a gap and asks you. If you approve reading it, add it to `feature-sources.md` and run that analyze task again as a new attempt.
- Give a proposed answer and its reason with each question. It counts only after a person approves or changes it. No reply or a skip is not approval.
- If sources conflict, ask. Do not pick one silently.
- If the backend has not given the contract for an API need, the question to Backend proposes a draft contract: the method and path, and a response example with field types, built from the requirement and the design. Then ask the person whether to wait for Backend or build on the draft. Building on the draft defers the question: record who agreed. The draft is a proposal the person approved, not a guess.
- Without a Figma design, skip `analyze-design` and record why.

## Exit criteria

- [ ] Every focused source has been read.
- [ ] `feature-discovery.md` is written and has `status: complete`.
- [ ] No blocking question is open. A question is blocking if its answer could change scope, behavior or acceptance criteria, unless a person agrees to defer it.
