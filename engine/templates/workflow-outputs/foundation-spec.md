---
featureId: "{{feature-folder-name}}"
name: "{{Foundation Name}}"
status: draft                       # draft | approved
approvedBy: ""                      # Filled in on approval
approvedAt: ""                      # YYYY-MM-DD
---

<!--
How to fill this in:
- Write in English. Keep source terms in other languages as they are.
- Describe what the shared pieces offer and how they look. Leave the file layout and the order of work to planning.
- Give every item a source: Figma component or variable, a finding ID from codebase-findings.md (C-1), a document, or "Answer: name, date".
- Keep every section. If one does not apply, write "Not applicable: reason".
- If the content changes after approval, set status back to draft.
-->

# {{Foundation Name}}

> Purpose: define the shared UI pieces {{Foundation Name}} adds or changes, so they can be planned and built.
>
> Owner: {{name}} | Last reviewed: {{YYYY-MM-DD}}

## Table of Contents

- [TL;DR](#tldr)
- [Background Context](#background-context)
- [Scope](#scope)
- [Design tokens](#design-tokens)
- [Components](#components)
- [Component details](#component-details)
- [Existing usages](#existing-usages)
- [Acceptance criteria](#acceptance-criteria)
- [Open questions](#open-questions)

## TL;DR

{{What is added or changed, and which features need it, in 1-3 sentences.}}

## Background Context

{{Why this foundation is needed now, and what the repository has today.}}

## Scope

| In scope | Out of scope |
|---|---|
| {{component, layout or token group}} | {{what is left out, and why}} |

## Design tokens

One row per token. A component uses a token, never a raw value. "Exists in code" compares the Figma variable with the repository's theme.

| ID | Token in code | Figma variable | Value for each mode | Exists in code | Source |
|---|---|---|---|---|---|
| TK-1 | {{name in code, such as color.text.primary}} | {{Figma variable name}} | {{light: value; dark: value}} | {{yes, no, or differs: what differs}} | {{source}} |

## Components

One row per component or layout. "Action" says what this run does with it.

| ID | Component | Kind | Figma component | Exists in code | Action | Source |
|---|---|---|---|---|---|---|
| CMP-1 | {{name}} | {{component or layout}} | {{component name and node ID}} | {{file path, or "no"}} | {{new, extend or replace}} | {{source}} |

## Component details

One section for each row of Components.

### CMP-1: {{Name}}

<img src="../01-collect-inputs/design-snapshots/{{node-id}}.png" width="240">

**Props and variants.** Every Figma property maps to a prop, or is out of scope with a reason.

| Prop | Values | Default | Figma property | Source |
|---|---|---|---|---|
| {{prop}} | {{values}} | {{default}} | {{Figma property, or "none"}} | {{source}} |

**States.**

| State | What the user sees | Tokens used | Source |
|---|---|---|---|
| {{default, hover, focus, active, disabled, loading, error, or a state a source names}} | {{description}} | {{TK-IDs}} | {{source, or "Proposed"}} |

**Accessibility.** {{Role, keyboard behavior, focus order and label. Source, or "Proposed".}}

## Existing usages

Places in the repository that use an older version of a component or a raw value this run replaces. "Migrate now" means this run moves it to the new piece.

| ID | Place | Uses today | Replaced by | Migrate now | Source |
|---|---|---|---|---|---|
| USE-1 | {{file path}} | {{old component or raw value}} | {{CMP-ID or TK-ID}} | {{yes, or "no: reason"}} | {{finding ID}} |

## Acceptance criteria

Each criterion names the component or token it checks, and can be checked as pass or fail. Cover every variant and state, and every usage marked "Migrate now".

### AC-1: {{Short title}}

- **Given** {{component, variant and props, or a screen that uses it}}
- **When** {{it is shown, or the user acts}}
- **Then** {{result that can be checked, such as "matches Figma node X" or "focus ring uses TK-3"}}

Checks: {{CMP-ID, TK-ID or USE-ID}} | Source: {{source}}

## Open questions

Blocking means the answer could change scope, the props, the tokens or acceptance criteria. If a person agrees to defer a question, mark it non-blocking and record who agreed. A spec with an open blocking question cannot be approved.

| ID | Question | Blocking | Who answers | Answer | Evidence |
|---|---|---|---|---|---|
| Q-1 | {{question}} | {{yes or no}} | {{name or role}} | {{answer or "open"}} | {{link, "notes.md" or "in chat"}} |
