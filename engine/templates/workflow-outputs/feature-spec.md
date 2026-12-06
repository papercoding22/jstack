---
featureId: "{{feature-folder-name}}"
name: "{{Feature Name}}"
affectedScreens:                         # Every page or screen this feature adds or changes
  - "{{Page or screen name}}"
status: draft                       # draft | approved
approvedBy: ""                      # Filled in on approval
approvedAt: ""                      # YYYY-MM-DD
---

<!--
How to fill this in:
- Write in English. Keep source terms in other languages as they are.
- Describe behavior and needs. Leave technical decisions to planning.
- Give every item a source: Figma frame, Jira ticket, Confluence page, API doc, or "Answer: name, date".
- Keep every section. If one does not apply, write "Not applicable: reason".
- If the content changes after approval, set status back to draft.
-->

# {{Feature Name}}

> Purpose: define what the {{Feature Name}} feature must do.
>
> Owner: {{name}} | Last reviewed: {{YYYY-MM-DD}}

## Table of Contents

- [TL;DR](#tldr)
- [Background Context](#background-context)
- [Goal](#goal)
- [Scope](#scope)
- [User flows](#user-flows)
- [Business rules](#business-rules)
- [UI states and screens](#ui-states-and-screens)
- [Data and API needs](#data-and-api-needs)
- [Non-functional needs](#non-functional-needs)
- [Acceptance criteria](#acceptance-criteria)
- [Open questions](#open-questions)

## TL;DR

{{The feature and its main behavior in 1-3 sentences.}}

## Background Context

{{Only what the reader needs to understand the rest: the current behavior, the problem and any new terms.}}

## Goal

{{The user problem and the result we want.}} (Source: {{source}})

## Scope

**In scope**

- {{item}} (Source: {{source}})

**Out of scope**

- {{item}} (Source: {{source}})

## User flows

### UF-1: {{Flow name}}

1. {{User step and system response}}

**Error path:** {{what can fail and what the user sees}}

Source: {{source}}

## Business rules

| ID | Rule | Source |
|---|---|---|
| BR-1 | {{validation, permission, sorting or limit}} | {{source}} |

## UI states and screens

Show the design of each row as a thumbnail of its screenshot from `01-collect-inputs/design-snapshots/`, so the reviewer sees it without opening Figma.

| Screen | State | What the user sees | Design | Source | AC |
|---|---|---|---|---|---|
| {{screen}} | {{default, loading, empty, error, success, or a state a source names}} | {{description}} | {{thumbnail `<img src="../01-collect-inputs/design-snapshots/<node-id>.png" width="240">`, or "No design"}} | {{source, or "Proposed" if no design}} | {{acceptance criterion IDs that check it}} |

## Data and API needs

| ID | Need | Exists today | Source |
|---|---|---|---|
| API-1 | {{field or endpoint the feature depends on}} | {{yes, no or unknown}} | {{source}} |

## Non-functional needs

| Area | Requirement | Source |
|---|---|---|
| Performance | {{requirement or "Not applicable: reason"}} | {{source}} |
| Accessibility | {{requirement or "Not applicable: reason"}} | {{source}} |
| Languages | {{requirement or "Not applicable: reason"}} | {{source}} |
| Analytics | {{requirement or "Not applicable: reason"}} | {{source}} |

## Acceptance criteria

### AC-1: {{Short title}}

- **Given** {{starting situation}}
- **When** {{user action or event}}
- **Then** {{result that can be checked}}

Source: {{source}}

## Open questions

Blocking means the answer could change scope, behavior or acceptance criteria. If a person agrees to defer a question, mark it non-blocking and record who agreed. A spec with an open blocking question cannot be approved.

| ID | Question | Blocking | Who answers | Answer | Evidence |
|---|---|---|---|---|---|
| Q-1 | {{question}} | {{yes or no}} | {{name}} | {{answer or "open"}} | {{link, "notes.md" or "in chat", or "-" if open}} |
