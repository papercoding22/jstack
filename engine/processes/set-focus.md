---
id: "set-focus"
name: "Set Focus"
description: "Agree with a person which parts of the sources to read and which to skip"
version: 1
status: draft
needsPerson: true
delegate: false
---

# Set Focus

> Purpose: define how to agree which parts of the sources matter for a piece of work.
>
> Owner: Trung | Last reviewed: 2026-12-06

## Table of Contents

- [TL;DR](#tldr)
- [Background Context](#background-context)
- [Inputs and outputs](#inputs-and-outputs)
- [Steps](#steps)
- [Rules](#rules)
- [Acceptance criteria](#acceptance-criteria)

## TL;DR

Skim only the structure of each source, propose what to read and what to skip with a reason, and wait for a person to confirm or correct it.

## Background Context

Sources are often large and mostly unrelated to the work. Reading everything wastes time and mixes in wrong information. A short agreement on where to look keeps later reading small.

## Inputs and outputs

The task gives a value for each name.

| Type | Name | Required | Description |
|---|---|---|---|
| Input | sources | yes | The list of sources, each readable or not needed |
| Input | purpose | yes | What the work is for, in one or two sentences |
| Output | focus | yes | One row per source: what to read, what to skip and why |
| Output | confirmation | yes | Who confirmed the focus and when |

## Steps

Record the start and result of each step in the process handoff.

| ID | Step | Result |
|---|---|---|
| skim | Look only at structure: page and frame names, headings and ticket titles | Outline of each source |
| propose | For each source, propose what to read and what to skip, with a reason tied to `purpose` | Proposed `focus` |
| confirm | Ask the person to approve or correct it. Apply the corrections and ask again if they change a lot | Confirmed `focus` |
| record | Record the focus and who confirmed it and when | `focus` and `confirmation` |

## Rules

- Do not read the content of a part during the skim.
- Give a reason with every item to read or skip.
- A proposal counts only after the person approves or changes it. No reply or a skip is not approval.
- Reading outside the confirmed focus needs a question first. If approved, add it to `focus` with who approved and when.
- If the person leaves, set the status to `waiting_for_input` and keep the proposal in the handoff.

Example: for a feature about sorting a list, read the frames for the list screen and skip the settings pages.

## Acceptance criteria

- [ ] Every source has a focus row.
- [ ] Every row has a reason.
- [ ] A person confirmed the focus, and `confirmation` names them.
