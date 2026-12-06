---
id: "{{workflow-id}}"               # Same as the folder name, e.g. build-fe-feature
name: "{{Workflow Name}}"
description: "{{One sentence about the workflow}}"
version: 1                          # Raise when the definition changes; each run records it
status: draft                       # Definition status: draft | active | deprecated
---

# {{Workflow Name}}

> Purpose: {{one sentence that says what this document is for}}.
>
> Owner: {{name}} | Last reviewed: {{YYYY-MM-DD}}

## Table of Contents

- [TL;DR](#tldr)
- [Background Context](#background-context)
- [Goal](#goal)
- [Visual overview](#visual-overview)
- [When to use it](#when-to-use-it)
- [Inputs and outputs](#inputs-and-outputs)
- [Phases](#phases)
- [Stages](#stages)
- [Completion criteria](#completion-criteria)

## TL;DR

{{What this workflow does and its result, in 1-3 sentences.}}

## Background Context

{{Only what the reader needs to understand the rest: where this workflow fits and any new terms.}}

## Goal

{{What is true when this workflow succeeds.}}

## Visual overview

{{A diagram of the phases in order. For each phase, its stages with their processes and outputs, and a stop where a person approves. Explain any symbols under "How to read it".}}

```mermaid
flowchart TD
  IN(["Input: {{inputs}}"])

  subgraph P1["Phase 1: {{Phase Name}}"]
    subgraph S11["01 {{Stage Name}}"]
      a["{{process}}"] --> b["{{process}}"] --> o1(["{{output file}}"])
    end
  end

  A1{"You approve {{output}}"}
  OUT(["Output: {{final result}}"])

  IN --> P1 --> A1 --> OUT
```

How to read it:

- {{symbol and meaning}}

## When to use it

**Use it when:** {{kind of request that fits}}

**Do not use it when:** {{kind of request that does not fit, and what to use instead}}

## Inputs and outputs

| Type | Item | Description |
|---|---|---|
| Input | {{item}} (required or optional) | {{what it is and where it comes from}} |
| Output | {{item}} | {{what it is and where it is saved}} |

## Phases

Phases run in order.

| Sequence | ID | Name | Description | Phase file |
|---|---|---|---|---|
| 1 | {{phase-id}} | {{Phase Name}} | {{one sentence}} | [phase.md]({{phase-id}}/phase.md) |

## Stages

All stages in run order, grouped by phase. The phase file is the source of truth.

| Phase | Sequence | ID | Name | Description | Stage file |
|---|---|---|---|---|---|
| {{phase-id}} | 1 | {{stage-id}} | {{Stage Name}} | {{one sentence}} | [stage.md]({{phase-id}}/{{stage-id}}/stage.md) |

## Completion criteria

The workflow is done when:

- [ ] All phases are complete.
- [ ] {{condition on the final result}}
