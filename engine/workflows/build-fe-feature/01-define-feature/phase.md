---
id: "01-define-feature"
name: "Define Feature"
description: "Turn the initial inputs into an approved feature spec"
sequence: 1
status: draft
requiresApproval: true
---

# Define Feature

> Purpose: describe the first phase of the build-fe-feature workflow.
>
> Owner: Trung | Last reviewed: 2026-12-06

## Table of Contents

- [TL;DR](#tldr)
- [Background Context](#background-context)
- [Goal](#goal)
- [Inputs and outputs](#inputs-and-outputs)
- [Entry and exit criteria](#entry-and-exit-criteria)
- [Stages](#stages)
- [Human approval](#human-approval)

## TL;DR

The phase turns the initial inputs into an approved feature spec, in three stages: collect inputs, analyze and clarify, and write the spec.

## Background Context

This is the first [phase](../../../docs/workflow-entities/phase.md) of [build-fe-feature](../workflow.md). Planning and coding start only from an approved spec, so the unknowns are found before any code is written.

## Goal

The feature is clear enough to plan: what it does, how it looks and how to check it.

## Inputs and outputs

Paths are relative to the feature folder, `<feature-folder>`. Each output is saved in the folder of the stage that produces it.

| Type | Item | Description |
|---|---|---|
| Input | Confluence spec (expected) | Links to the spec pages. Usually the main source, and it may cover many features |
| Input | Figma design (expected for UI changes) | A link to the file, or exported images in `assets/` |
| Input | Short idea or ticket (optional) | Names the feature and gives hints on where to look: in chat, `notes.md` or a file in `assets/` |
| Input | Jira links (optional) | Links, or exports in `assets/` if the agent cannot open them |
| Input | API docs (optional) | Links or files in `assets/` |
| Input | Extra context (optional) | Your explanations in `notes.md` or in chat |
| Output | `01-define-feature/01-collect-inputs/feature-sources.md` | The agreed focus, written from [the template](../../../templates/workflow-outputs/feature-sources.md) |
| Output | `01-define-feature/02-analyze-and-clarify/feature-discovery.md` | Findings, screens, gaps and answers, written from [the template](../../../templates/workflow-outputs/feature-discovery.md) |
| Output | `01-define-feature/02-analyze-and-clarify/questions-to-send.md` | Open questions grouped by who answers them, written from [the template](../../../templates/workflow-outputs/questions-to-send.md) |
| Output | `01-define-feature/03-write-spec/feature-spec.md` | Written from [the template](../../../templates/workflow-outputs/feature-spec.md) |

Answers given in chat are recorded in `feature-spec.md`, so a later session does not depend on the chat.

## Entry and exit criteria

**Entry (the phase can start when):**

- [ ] The feature folder exists.
- [ ] At least one written source is available: a spec page, a ticket or a short idea.

**Exit (the phase is done when):**

- [ ] `feature-spec.md` has every section of the template.
- [ ] Each acceptance criterion can be checked as pass or fail.
- [ ] No blocking question is open. A question is blocking if its answer could change scope, behavior or acceptance criteria, unless a person agrees to defer it.
- [ ] Non-blocking questions are listed in `feature-spec.md`.
- [ ] Every data and API need in `feature-spec.md` is `agreed` or `draft`, and every `draft` names who approved it.
- [ ] A person has approved `feature-spec.md`.

## Stages

Stages run in order.

| Sequence | ID | Name | Description | Input | Output | Stage file |
|---|---|---|---|---|---|---|
| 1 | 01-collect-inputs | Collect Inputs | Gather the sources and agree what to read | Confluence spec, Figma design, short idea or ticket | `feature-sources.md` | [stage.md](01-collect-inputs/stage.md) |
| 2 | 02-analyze-and-clarify | Analyze and Clarify | Read the focused sources and resolve gaps | `feature-sources.md` | `feature-discovery.md` | [stage.md](02-analyze-and-clarify/stage.md) |
| 3 | 03-write-spec | Write Spec | Write the feature spec and check it | `feature-sources.md`, `feature-discovery.md` | `feature-spec.md` | [stage.md](03-write-spec/stage.md) |

Without a Figma design, UI states come from the written requirement and are marked as proposed in `feature-spec.md`.

## Human approval

Required. The person reviews scope, user flows, business rules, acceptance criteria, UI states and remaining open questions. On approval, the agent sets `status: approved`, `approvedBy` and `approvedAt` in the file. If changes are requested, the agent updates `feature-spec.md` and asks for approval again. Planning does not start until it is approved.
