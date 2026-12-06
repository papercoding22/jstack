---
id: "{{phase-id}}"                  # Same as the folder name, e.g. 01-define-feature
name: "{{Phase Name}}"
description: "{{One sentence about the phase}}"
sequence: 1                         # Position of this phase in the workflow
status: draft                       # Definition status: draft | active | deprecated
requiresApproval: false             # true: wait for a person before the next phase
---

# {{Phase Name}}

> Purpose: {{one sentence that says what this document is for}}.
>
> Owner: {{name}} | Last reviewed: {{YYYY-MM-DD}}

## Table of Contents

- [TL;DR](#tldr)
- [Background Context](#background-context)
- [Goal](#goal)
- [Inputs and outputs](#inputs-and-outputs)
- [Entry and exit criteria](#entry-and-exit-criteria)
- [Stages](#stages)
- [Human approval](#human-approval)

## TL;DR

{{What this phase does and its result, in 1-3 sentences.}}

## Background Context

{{Only what the reader needs to understand the rest: where this phase fits and any new terms.}}

## Goal

{{What is true when this phase succeeds.}}

## Inputs and outputs

| Type | Item | Description |
|---|---|---|
| Input | {{item}} | {{what it is and where it comes from}} |
| Output | {{item}} | {{what it is and where it is saved}} |

## Entry and exit criteria

**Entry (the phase can start when):**

- [ ] {{condition}}

**Exit (the phase is done when):**

- [ ] {{condition}}

## Stages

Stages run in order.

| Sequence | ID | Name | Description | Input | Output | Stage file |
|---|---|---|---|---|---|---|
| 1 | {{stage-id}} | {{Stage Name}} | {{one sentence}} | {{what the stage needs}} | {{what the stage produces}} | [{{file}}]({{path}}) |

## Human approval

{{If requiresApproval is true: what the person reviews, and what happens if they request changes. If false: write "Not required."}}
