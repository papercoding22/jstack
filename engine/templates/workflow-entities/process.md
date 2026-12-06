---
id: "{{process-id}}"                # Same as the file name
name: "{{Process Name}}"
description: "{{One sentence about the process}}"
version: 1
status: draft                       # Definition status: draft | active | deprecated
needsPerson: false                  # true: the process asks a person questions
delegate: false                     # true: a sub-agent may run it. Needs needsPerson: false
changesCode: false                  # true: it changes code and commits. The executor's code rules apply
---

<!--
A process is reusable. Do not name a feature, stage, workflow or output file.
Say HOW to do the work. The task that uses the process says ON WHAT.
-->

# {{Process Name}}

> Purpose: define how to {{result of the process}}.
>
> Owner: {{name}} | Last reviewed: {{YYYY-MM-DD}}

## Table of Contents

- [TL;DR](#tldr)
- [Background Context](#background-context)
- [Inputs and outputs](#inputs-and-outputs)
- [Steps](#steps)
- [Rules](#rules)
- [Acceptance criteria](#acceptance-criteria)

## TL;DR

{{What the process does, in 1-3 sentences.}}

## Background Context

{{When it is useful and any new terms.}}

## Inputs and outputs

The task gives a value for each name.

| Type | Name | Required | Description |
|---|---|---|---|
| Input | {{inputName}} | {{yes or no}} | {{what it must contain}} |
| Output | {{outputName}} | {{yes or no}} | {{what it must contain}} |

## Steps

| ID | Step | Result |
|---|---|---|
| {{step-id}} | {{what to do}} | {{what exists when the step is done}} |

## Rules

- {{rule, or "None."}} Do not repeat the rules in executor.md.

## Acceptance criteria

- [ ] {{condition that can be checked as pass or fail}}
