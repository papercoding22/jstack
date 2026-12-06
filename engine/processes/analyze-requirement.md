---
id: "analyze-requirement"
name: "Analyze Requirement"
description: "Read written sources and record what they say, with where each fact came from"
version: 2
status: draft
needsPerson: false
delegate: true
---

# Analyze Requirement

> Purpose: define how to read written sources and record what they say.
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

Read only the agreed parts of written sources, record each fact with its source and area, and flag where sources disagree. Do not decide anything.

## Background Context

Written sources such as notes, tickets, documents and API docs hold the facts that later work depends on. A fact without a source cannot be checked, and a silent choice between two conflicting sources hides a problem. This process records what is there. Asking about what is missing is the job of [clarify-gaps](clarify-gaps.md).

## Inputs and outputs

The task gives a value for each name.

| Type | Name | Required | Description |
|---|---|---|---|
| Input | documents | yes | The parts of the written sources to read, each with its source ID |
| Input | purpose | yes | What the work is for, in one or two sentences |
| Input | areas | no | Topics to sort findings by, such as goal, scope or business rule |
| Output | findings | yes | One row per fact: ID, finding, area and source, recorded in the process handoff |

## Steps

Record the start and result of each step in the process handoff.

| ID | Step | Result |
|---|---|---|
| read | Read each part in `documents`, and nothing else | Notes per source |
| extract | Write each fact that relates to `purpose` as one finding, with its area and source | Draft `findings` |
| compare | Find findings that disagree. Mark each side as a conflict and name the other | Conflicts marked |
| record | Save the findings in the handoff | `findings` |

## Rules

- Read only what `documents` lists. If more seems needed, record it as not covered and say why. Do not read it.
- Every finding names its source and the part of it.
- One finding is one fact. Do not combine facts.
- Record what the source says, not what it should say. Do not add facts from common practice.
- If sources disagree, record both findings and mark the conflict. Do not choose.
- Never ask a person. A later task asks questions. If you cannot go on, set the status to `waiting_for_input`, keep the question in the handoff and stop.

Example: "Business rule: sorting covers all products (SRC-2, section 3)" and "Business rule: sorting covers the current page (SRC-3, ticket text). Conflicts with the finding above."

## Acceptance criteria

- [ ] Every part in `documents` was read.
- [ ] Every finding has a source and an area, if `areas` was given.
- [ ] Every conflict is marked on both sides.
- [ ] Nothing outside `documents` was read without approval.
