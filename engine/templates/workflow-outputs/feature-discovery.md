---
featureId: "{{feature-folder-name}}"
status: draft                       # draft | complete (no blocking question is open)
---

<!--
How to fill this in:
- Combine the Findings and Questions and answers of this stage's process handoffs.
- Record what was learned. The agreed requirements go in feature-spec.md.
- Give every row a source: SRC-ID from feature-sources.md, or an answer.
- "From" points to the handoff entry, such as analyze-design/F-1.
-->

# {{Feature Name}} Discovery

> Purpose: record what was learned about the {{Feature Name}} feature before writing its spec.
>
> Owner: {{name}} | Last reviewed: {{YYYY-MM-DD}}

## Table of Contents

- [TL;DR](#tldr)
- [Background Context](#background-context)
- [Findings](#findings)
- [Screens and states](#screens-and-states)
- [Conflicts and gaps](#conflicts-and-gaps)
- [Questions and answers](#questions-and-answers)
- [Coverage](#coverage)

## TL;DR

{{The most important things learned, and anything still open, in 1-3 sentences.}}

## Background Context

{{The feature in one or two lines and the current behavior, if the sources describe it.}}

## Findings

| ID | Area | Finding | Screen | Source | From |
|---|---|---|---|---|---|
| D-1 | {{goal, scope, user flow, business rule, data and API or non-functional}} | {{one fact}} | {{the screen and state it appears in, or "no UI"}} | {{SRC-ID and part}} | {{taskId/F-ID}} |

## Screens and states

One row per screen and state: what the spec says next to what the design shows. Every row that is not `agree` has a gap in Conflicts and gaps. Show each frame as a thumbnail of its screenshot from `design-snapshots/`, so a reader sees the design without opening Figma.

| Screen | State | Spec says | Design shows | Components | Match | Gap |
|---|---|---|---|---|---|---|
| {{screen}} | {{default, loading, empty, error, success, or a state a source names}} | {{finding IDs and a short summary, or "not covered"}} | {{thumbnail `<img src="../01-collect-inputs/design-snapshots/<node-id>.png" width="240">`, then the SRC-ID and frame and a short summary, or "not shown"}} | {{components}} | {{agree, conflict, spec only, design only or missing in both}} | {{G-ID, or "-" for agree}} |

## Conflicts and gaps

| ID | Conflict or gap | Between | Resolved by |
|---|---|---|---|
| G-1 | {{what disagrees or is missing, or "None."}} | {{sources}} | {{question ID or "open"}} |

## Questions and answers

Blocking means the answer could change scope, behavior or acceptance criteria. If a person agrees to defer a question, mark it non-blocking and record who agreed.

| ID | Question | Owner | Blocking | Proposed answer and reason | Answer | Answered by and date | Evidence | From |
|---|---|---|---|---|---|---|---|---|
| Q-1 | {{question}} | {{who answers it}} | {{yes or no}} | {{proposal and why}} | {{answer or "open"}} | {{name, YYYY-MM-DD}} | {{link, or "notes.md", or "in chat"}} | {{taskId/Q-ID}} |

## Coverage

| Source | Read fully | Not read and why |
|---|---|---|
| {{SRC-ID}} | {{yes or no}} | {{part and reason, or "None."}} |
