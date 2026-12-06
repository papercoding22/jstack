---
id: "clarify-gaps"
name: "Clarify Gaps"
description: "Resolve missing or conflicting information by asking a person"
version: 2
status: draft
needsPerson: true
delegate: false
changesCode: false
---

# Clarify Gaps

> Purpose: define how to resolve missing or conflicting information.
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

Compare what is known with a checklist, then ask only about what is still unknown, with a proposed answer for each question.

## Background Context

Gaps found early are cheaper to fix than gaps found later. A blocking question is one whose answer could change scope, behavior or acceptance criteria.

## Inputs and outputs

The task gives a value for each name.

| Type | Name | Required | Description |
|---|---|---|---|
| Input | knownInformation | yes | What has been learned so far, with sources |
| Input | checklist | yes | Topics that must be covered |
| Output | answers | yes | Every question with its proposal, answer and who answered |
| Output | report | no | A document combining what is known and the answers, using the template the task names. If the task names none, use [the clarification report template](../templates/workflow-entities/clarification-report.md) |

## Steps

| ID | Step | Result |
|---|---|---|
| compare | Mark each checklist topic as answered, missing, conflicting or not applicable | Marked checklist |
| ask | Ask about missing and conflicting topics, blocking ones first, in small groups, each with a proposed answer and reason | Pending questions |
| record | Record each answer. Ask again if an answer opens a new gap | `answers` |
| write-report | If the task asks for `report`, write it | `report` |

## Rules

- Base a proposed answer on `knownInformation`. If it rests only on common practice, say so.
- A question stops blocking only if a person agrees to defer it. Record who agreed.

Example: "How should ties be ordered? Proposed: newest first, because the sources use that order by default."

## Acceptance criteria

- [ ] Every checklist topic is answered, deferred or marked not applicable.
- [ ] No blocking question is open.
- [ ] No answer comes from a proposal that was not approved.
- [ ] Every requested output exists.
