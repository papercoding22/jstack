---
id: "02-analyze-and-clarify"
name: "Analyze and Clarify"
description: "Read the focused sources and the repository, then resolve gaps"
sequence: 2
status: draft
requiresApproval: false
rounds: false
---

# Analyze and Clarify

> Purpose: define stage 2 of the Define Foundation phase.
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

The stage reads the focused written sources, the Figma components and variables, and the repository's components, theme and usages. It then asks about gaps, with a proposed answer for each question. The results are `codebase-findings.md` and `foundation-discovery.md`.

## Background Context

It runs after the focus is confirmed in [Collect Inputs](../01-collect-inputs/stage.md). A foundation spec has to say, for each piece, whether it is new, extends what exists or replaces it. That needs the design and the code side by side. `analyze-requirement`, `analyze-design` and `analyze-code` do not depend on each other. `clarify-gaps` runs when all three are done. The repository is read only.

## Goal

The design and the current code are understood side by side, and no blocking question is open.

## Inputs and outputs

| Type | Item | Description |
|---|---|---|
| Input | `01-define-foundation/01-collect-inputs/feature-sources.md` | The confirmed focus |
| Input | `<repo>` | The app's repository, cloned by you |
| Output | `01-define-foundation/02-analyze-and-clarify/codebase-findings.md` | In the stage folder of the feature, written from [the template](../../../../templates/workflow-outputs/codebase-findings.md) |
| Output | `01-define-foundation/02-analyze-and-clarify/foundation-discovery.md` | In the stage folder of the feature, combined from the handoffs using [the template](../../../../templates/workflow-entities/clarification-report.md) |
| Output | `01-define-foundation/02-analyze-and-clarify/questions-to-send.md` | The open questions, grouped by who answers them, ready for you to send |

## Processes

Each task is carried out by exactly one process.

| ID | Name | Description | Depends on | Repeat for | Process | Role |
|---|---|---|---|---|---|---|
| analyze-requirement | Analyze Requirement | Read the focused written sources: the idea, ticket and design system docs | none | none | [analyze-requirement](../../../../processes/analyze-requirement.md) | none |
| find-repo | Find Repo | Check the app's repository is available and record its branch and commit | none | none | [find-repo](../../../../processes/find-repo.md) | none |
| analyze-design | Analyze Design | Read the focused Figma components and variables: props, variants, states and token values | none | none | [analyze-design](../../../../processes/analyze-design.md) | none |
| analyze-code | Analyze Code | Read the repository's components, theme and design tokens, and where they are used | find-repo | none | [analyze-code](../../../../processes/analyze-code.md) | none |
| clarify-gaps | Clarify Gaps | Compare the design with the code and ask about missing or conflicting information | analyze-requirement, analyze-design, analyze-code | none | [clarify-gaps](../../../../processes/clarify-gaps.md) | senior-frontend |

## Process inputs and outputs

A process is reusable. The task gives it the context for this stage. `find-repo` creates `codebase-findings.md` from [the template](../../../../templates/workflow-outputs/codebase-findings.md) and fills the Repository table. `analyze-code` fills Findings, Reusable code and Component map. `clarify-gaps` fills Questions and answers, Coverage, the TL;DR and Background Context. Spec fit is written "Not applicable: in this workflow the code is read before the spec. The Exists in code columns of `foundation-spec.md` hold the fit."

### analyze-requirement

| Name | Value |
|---|---|
| `documents` | The written-source passages marked `read` in the Focus table of `01-define-foundation/01-collect-inputs/feature-sources.md`: notes, tickets and design system docs |
| `purpose` | Build the shared components, layouts and tokens this folder is for, as named in `notes.md` or the ticket |
| `areas` | Scope, the features that need it, naming, usage rules, accessibility, theming |
| `findings` | Recorded in the process handoff |

### find-repo

| Name | Value |
|---|---|
| `repoPath` | `<repo>`, from the run header |
| `expectedBranch` | The branch you name, if any |
| `repo` | The Repository table of `codebase-findings.md` |

### analyze-design

| Name | Value |
|---|---|
| `designs` | The design passages marked `read` in the Focus table of `01-define-foundation/01-collect-inputs/feature-sources.md`. Read each component set from its saved snapshot in `01-define-foundation/01-collect-inputs/design-snapshots/`: the `.png` to see it, and the `.xml` for its variants, properties and layer names. For the variables and their values in each mode, call Figma `get_variable_defs`. Before any other Figma call, call `create_session` with the file key, as the Figma server instructions say |
| `purpose` | Build the shared components, layouts and tokens this folder is for, as named in `notes.md` or the ticket |
| `states` | Default, hover, focus, active, disabled, loading, error, and any state a variant property names |
| `screens` | One row per component and state, with its variant properties and the variables it uses. Recorded in the Result of the process handoff |
| `findings` | Recorded in the process handoff |

### analyze-code

| Name | Value |
|---|---|
| `repo` | The result of `find-repo` |
| `focus` | Each component, layout and token group in the Focus table of `feature-sources.md`, by its Figma name and any names you gave |
| `purpose` | Define the foundation spec: what exists today, what it is called, and where it is used |
| `lookFor` | Existing components with the same role and their props; the theme or token files and how components read them; raw colors, sizes and spacing written in components instead of tokens; every place that uses a component or raw value this run may replace; styling approach; component docs or stories, such as Storybook; existing tests and visual tests; the commands that run lint, type check and tests (area `check command`); naming and file patterns; the commit message convention. If the team uses Code Connect, start from Figma `get_code_connect_map`. Otherwise match the component names in the `.xml` files with the repository |
| `findings` | The Findings table of `codebase-findings.md` |
| `reusable` | The Reusable code and Component map tables of `codebase-findings.md` |

### clarify-gaps

| Name | Value |
|---|---|
| `knownInformation` | `01-define-foundation/01-collect-inputs/feature-sources.md`, `codebase-findings.md` and the results of `analyze-requirement` and `analyze-design` |
| `checklist` | Scope: which components, layouts and token groups; for each token, its code name, its value in each mode, and whether the code has it, differs or lacks it; for each component, whether it is new, extends an existing one or replaces it; every Figma property mapped to a prop, or out of scope; prop names and defaults that match the repository's conventions; states: default, hover, focus, active, disabled, loading, error; sizes and responsive behavior; accessibility: role, keyboard, focus and label; theming and modes, such as dark mode; existing usages: which to migrate in this run and which to leave, with a reason; whether the design and the code disagree, written as one gap each |
| `answerers` | Designer: variants, states, token values and visual details. You or the tech lead: names, props, what to replace, which usages to migrate, and everything else |
| `answers` | Recorded in the process handoff |
| `messages` | `01-define-foundation/02-analyze-and-clarify/questions-to-send.md`, using [the template](../../../../templates/workflow-outputs/questions-to-send.md) |
| `report` | `01-define-foundation/02-analyze-and-clarify/foundation-discovery.md`, using [the template](../../../../templates/workflow-entities/clarification-report.md) |

## Rules

- Read only what `feature-sources.md` lists, and `<repo>`. Never change the repository.
- If the repository is missing, ask you to clone it. Do not clone it.
- Code first: answer a question from the code before asking. Ask only what the code cannot answer.
- Give a proposed answer and its reason with each question. It counts only after a person approves or changes it. No reply or a skip is not approval.
- If the design and the code disagree, ask. Do not pick one silently. A different value in code is a gap, not a decision.
- Without a Figma source, skip `analyze-design` and record why.

## Exit criteria

- [ ] Every focused source has been read.
- [ ] The repository state is recorded.
- [ ] Every item in the focus has a code finding or is marked not found.
- [ ] `codebase-findings.md` and `foundation-discovery.md` are written and have `status: complete`.
- [ ] No blocking question is open. A question is blocking if its answer could change scope, the props, the tokens or acceptance criteria, unless a person agrees to defer it.
