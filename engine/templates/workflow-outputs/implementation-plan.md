---
featureId: "{{feature-folder-name}}"
status: draft                       # draft | approved
approvedBy: ""                      # Filled in on approval
approvedAt: ""                      # YYYY-MM-DD
---

<!--
How to fill this in:
- Plan from the approved feature spec and the codebase findings. Do not change the spec here.
- Give every item a source: a spec ID (BR-1, AC-1), a finding ID (C-1) or an answer.
- Reuse existing code before adding new code. Name the file paths.
- Keep every section. If one does not apply, write "Not applicable: reason".
- A work item is one reviewable change. Split anything sized L.
- If the content changes after approval, set status back to draft.
-->

# {{Feature Name}} Implementation Plan

> Purpose: define how the {{Feature Name}} feature will be built.
>
> Owner: {{name}} | Last reviewed: {{YYYY-MM-DD}}

## Table of Contents

- [TL;DR](#tldr)
- [Background Context](#background-context)
- [Approach](#approach)
- [Changes by area](#changes-by-area)
- [Data and API](#data-and-api)
- [Work items](#work-items)
- [Risks and open questions](#risks-and-open-questions)

## TL;DR

{{The approach and the number of work items in 1-3 sentences.}}

## Background Context

{{Only what the reader needs to understand the rest: the spec in one line and the code it changes.}}

## Approach

{{The chosen approach in a few sentences.}}

| Decision | Reason | Alternative not chosen | Source |
|---|---|---|---|
| {{decision}} | {{why}} | {{option and why not}} | {{C-ID or spec ID}} |

## Changes by area

| Area | File | Change | Source |
|---|---|---|---|
| {{route, component, state, API client, styling or text}} | {{path, marked "new" if it does not exist}} | {{what changes}} | {{spec ID and finding ID}} |

## Data and API

For a need with `Contract: draft` in the spec, the plan is `build on draft`. One work item adds the API client for it in one place, with mock data, before the work items that use it. Other work items call that client and never name the endpoint or the response shape.

| Need | Today | Plan | Source |
|---|---|---|---|
| {{API-1}} | {{what exists}} | {{use as is, change, build on draft (WI-ID) or ask the backend}} | {{finding ID or answer}} |

## Work items

Ordered. Each item is one reviewable change.

| ID | Title | What to do | Files | Satisfies | Depends on | Size |
|---|---|---|---|---|---|---|
| WI-1 | {{short title}} | {{what to do}} | {{paths}} | {{AC and BR IDs}} | {{WI-ID or none}} | {{S, M or L}} |

## Risks and open questions

| ID | Risk or question | Blocking | Mitigation or who answers |
|---|---|---|---|
| R-1 | {{risk}} | {{yes or no}} | {{mitigation or name}} |
