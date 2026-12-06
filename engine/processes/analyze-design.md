---
id: "analyze-design"
name: "Analyze Design"
description: "Read design sources and record the screens, states and components they show"
version: 2
status: draft
needsPerson: false
delegate: true
---

# Analyze Design

> Purpose: define how to read design sources and record the screens, states and components they show.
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

Read only the agreed design frames, list every screen with its states and components, and mark the states the design does not show.

## Background Context

A design shows how something looks, but often only the default state. Loading, empty and error states are easy to miss. Listing what is shown and what is missing makes those gaps visible. Asking about them is the job of [clarify-gaps](clarify-gaps.md).

## Inputs and outputs

The task gives a value for each name.

| Type | Name | Required | Description |
|---|---|---|---|
| Input | designs | yes | The design parts to read, such as frames or pages, each with its source ID |
| Input | purpose | yes | What the work is for, in one or two sentences |
| Input | states | no | The states to look for on each screen, such as default, loading, empty, error and success |
| Output | screens | yes | One row per screen and state: screen, state, what the design shows, components and source. Recorded in the Result of the process handoff |
| Output | findings | yes | Other facts the design shows, with source. Recorded in the process handoff |

## Steps

Record the start and result of each step in the process handoff.

| ID | Step | Result |
|---|---|---|
| read | Open each part in `designs`, and nothing else | Notes per frame |
| list | List each screen, the states it shows and the components on it | Draft `screens` |
| find-missing | For each screen, mark every state in `states` that no frame shows as "Missing from design" | Missing states marked |
| record | Save `screens` and `findings` in the handoff | `screens` and `findings` |

## Rules

- Read only what `designs` lists. If more seems needed, record it as not covered and say why. Do not read it.
- Describe what the design shows, not what it should show.
- Do not invent a state. If no frame shows it, write "Missing from design".
- Give each row the frame or page it came from.
- If two frames disagree, record both and mark the conflict. Do not choose.
- Use the design tools you were given. If a frame cannot be opened, record it as not read and say why. Do not guess its content.
- Never ask a person. A later task asks questions. If you cannot go on, set the status to `waiting_for_input`, keep the question in the handoff and stop.

Example: "Product list | empty | Missing from design".

## Acceptance criteria

- [ ] Every part in `designs` was read.
- [ ] Every screen has a row for each state in `states`, shown or missing, if `states` was given.
- [ ] Every row has a source frame.
- [ ] No state was invented.
