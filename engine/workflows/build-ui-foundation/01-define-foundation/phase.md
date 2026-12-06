---
id: "01-define-foundation"
name: "Define Foundation"
description: "Turn the design system sources and the current code into an approved foundation spec"
sequence: 1
status: draft
requiresApproval: true
---

# Define Foundation

> Purpose: describe the first phase of the build-ui-foundation workflow.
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

The phase turns the Figma components and variables, and what the repository already has, into an approved foundation spec, in three stages: collect inputs, analyze and clarify, and write the spec.

## Background Context

This is the first [phase](../../../docs/workflow-entities/phase.md) of [build-ui-foundation](../workflow.md). Unlike a feature, a foundation cannot be defined without the code: whether a component is new, extended or replaced depends on what the repository has. So the repository is read here, in phase 1, and only read.

## Goal

The foundation is clear enough to plan: which tokens and components, which props, variants and states, what replaces what, and how to check it.

## Inputs and outputs

Paths are relative to the feature folder, `<feature-folder>`. Each output is saved in the folder of the stage that produces it.

| Type | Item | Description |
|---|---|---|
| Input | Figma design system (expected) | A link to the library file or the pages with the components and variables |
| Input | Short idea or ticket (expected) | Names the components and tokens, and the features that need them: in chat, `notes.md` or a file in `assets/` |
| Input | Design system docs (optional) | Confluence pages or files in `assets/` with usage rules |
| Input | Extra context (optional) | Your explanations in `notes.md` or in chat |
| Input | App repository (required) | The app's repository at `<repo>`, cloned by you. Read only in this phase |
| Output | `01-define-foundation/01-collect-inputs/feature-sources.md` | The agreed focus, written from [the template](../../../templates/workflow-outputs/feature-sources.md) |
| Output | `01-define-foundation/02-analyze-and-clarify/codebase-findings.md` | What the repository has today, written from [the template](../../../templates/workflow-outputs/codebase-findings.md) |
| Output | `01-define-foundation/02-analyze-and-clarify/foundation-discovery.md` | Findings, gaps and answers, written from [the template](../../../templates/workflow-entities/clarification-report.md) |
| Output | `01-define-foundation/02-analyze-and-clarify/questions-to-send.md` | Open questions grouped by who answers them, written from [the template](../../../templates/workflow-outputs/questions-to-send.md) |
| Output | `01-define-foundation/03-write-spec/foundation-spec.md` | Written from [the template](../../../templates/workflow-outputs/foundation-spec.md) |

Answers given in chat are recorded in `foundation-spec.md`, so a later session does not depend on the chat.

## Entry and exit criteria

**Entry (the phase can start when):**

- [ ] The feature folder exists.
- [ ] A Figma design system source, or a short idea naming the components and tokens, is available.
- [ ] The app's repository is cloned at `<repo>`.

**Exit (the phase is done when):**

- [ ] `foundation-spec.md` has every section of the template.
- [ ] Every Figma property of a component in scope maps to a prop, or is out of scope with a reason.
- [ ] Each acceptance criterion can be checked as pass or fail.
- [ ] No blocking question is open. A question is blocking if its answer could change scope, the props, the tokens or acceptance criteria, unless a person agrees to defer it.
- [ ] Non-blocking questions are listed in `foundation-spec.md`.
- [ ] A person has approved `foundation-spec.md`.

## Stages

Stages run in order.

| Sequence | ID | Name | Description | Input | Output | Stage file |
|---|---|---|---|---|---|---|
| 1 | 01-collect-inputs | Collect Inputs | Gather the sources and agree what to read | Figma design system, short idea or ticket | `feature-sources.md` | [stage.md](01-collect-inputs/stage.md) |
| 2 | 02-analyze-and-clarify | Analyze and Clarify | Read the focused sources and the repository, then resolve gaps | `feature-sources.md`, `<repo>` | `codebase-findings.md`, `foundation-discovery.md` | [stage.md](02-analyze-and-clarify/stage.md) |
| 3 | 03-write-spec | Write Spec | Write the foundation spec and check it | `feature-sources.md`, `codebase-findings.md`, `foundation-discovery.md` | `foundation-spec.md` | [stage.md](03-write-spec/stage.md) |

Without a Figma source, props, states and token values come from the written sources and are marked `Proposed` in `foundation-spec.md`.

## Human approval

Required. The person reviews scope, tokens, components with their props and states, the existing usages to migrate, acceptance criteria and remaining open questions. On approval, the agent sets `status: approved`, `approvedBy` and `approvedAt` in the file. If changes are requested, the agent updates `foundation-spec.md` and asks for approval again. Planning does not start until it is approved.
