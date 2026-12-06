---
featureId: "{{feature-folder-name}}"
status: draft                       # draft | complete (no blocking question and no spec conflict is open)
---

<!--
How to fill this in:
- Combine the findings of the explore-codebase stage: the repo check, the code analysis and the answers.
- Every row has a source: a file path in the repo, or an answer. The repo is read only.
- "From" points to the handoff entry, such as analyze-code/F-1.
- A spec conflict means the code shows the spec cannot be built as written. It blocks the phase until a person decides.
-->

# {{Feature Name}} Codebase Findings

> Purpose: record what the code shows about building the {{Feature Name}} feature.
>
> Owner: {{name}} | Last reviewed: {{YYYY-MM-DD}}

## Table of Contents

- [TL;DR](#tldr)
- [Background Context](#background-context)
- [Repository](#repository)
- [Findings](#findings)
- [Reusable code](#reusable-code)
- [Component map](#component-map)
- [Spec fit](#spec-fit)
- [Questions and answers](#questions-and-answers)
- [Coverage](#coverage)

## TL;DR

{{What the code offers, whether the spec can be built as written, and anything still open, in 1-3 sentences.}}

## Background Context

{{The feature in one or two lines and why the code was read.}}

## Repository

| Item | Value |
|---|---|
| Path | {{repos/app-id}} |
| Branch | {{branch}} |
| Commit | {{short hash}} |
| Working tree | {{clean or has uncommitted changes}} |

## Findings

| ID | Area | Finding | Source | From |
|---|---|---|---|---|
| C-1 | {{route, component, state, API client, styling, test, check command or pattern}} | {{one fact}} | {{file path, with lines}} | {{taskId/F-ID}} |

## Reusable code

| Code | Path | What it gives | Why reuse it |
|---|---|---|---|
| {{component, hook or helper}} | {{file path}} | {{what it does}} | {{why it fits}} |

## Component map

One row per Figma component in the frames read. "None" means the component must be built. Name matching can miss, so a person corrects this table.

| Figma component | Repository component | How it was matched | Source |
|---|---|---|---|
| {{component name and frame}} | {{file path, or "none"}} | {{Code Connect, name match or person}} | {{finding ID}} |

## Spec fit

Can each part of the spec be built as written with this code? Use "yes", "no" or "unknown".

| Spec item | Fit | Evidence | Resolved by |
|---|---|---|---|
| {{BR-1, API-1 or AC-1}} | {{yes, no or unknown}} | {{finding ID or file path}} | {{Q-ID, or "None needed"}} |

## Questions and answers

Blocking means the answer could change scope, behavior or acceptance criteria. A spec conflict is always blocking. If a person agrees to defer a question, mark it non-blocking and record who agreed.

| ID | Question | Owner | Blocking | Proposed answer and reason | Answer | Answered by and date | Evidence | From |
|---|---|---|---|---|---|---|---|---|
| Q-1 | {{question, such as a question deferred in the spec}} | {{who answers it}} | {{yes or no}} | {{proposal and why, with the code evidence}} | {{answer or "open"}} | {{name, YYYY-MM-DD}} | {{link, or "notes.md", or "in chat"}} | {{taskId/Q-ID}} |

## Coverage

| Area read | Read fully | Not read and why |
|---|---|---|
| {{folder or file group}} | {{yes or no}} | {{part and reason, or "None."}} |
