---
id: "clarify-gaps"
name: "Clarify Gaps"
description: "Resolve missing or conflicting information by asking a person"
version: 3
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
| Input | answerers | no | Who answers which kind of question, such as a product owner for scope and a designer for UI states. The person in the chat answers everything else |
| Output | answers | yes | Every question with its owner, proposal, answer, who answered, and the evidence |
| Output | messages | no | The open questions grouped by owner, each group ready to paste and send, using the template the task names |
| Output | report | no | A document combining what is known and the answers, using the template the task names. If the task names none, use [the clarification report template](../templates/workflow-entities/clarification-report.md) |

## Steps

| ID | Step | Result |
|---|---|---|
| compare | Mark each checklist topic as answered, missing, conflicting or not applicable | Marked checklist |
| triage | Write a question for each missing or conflicting topic. Give each one an owner from `answerers`, a blocking flag, and a proposed answer with its reason | Draft questions |
| ask | Show the person the questions, blocking ones first, in small groups. The person answers the ones they can, and confirms or changes the owner of the rest | Answers and confirmed owners |
| draft | If the task asks for `messages`, write the open questions of each owner as one message. Give each question its ID, where the source says it with a short quote, and the proposed answer | `messages` |
| record | Record each answer with who gave it, when and the evidence. Ask again if an answer opens a new gap | `answers` |
| write-report | If the task asks for `report`, write it | `report` |

## Rules

- Base a proposed answer on `knownInformation`. If it rests only on common practice, say so.
- A question stops blocking only if a person agrees to defer it. Record who agreed.
- An answer from someone who is not in the chat needs evidence: a link to where it was given, such as a comment or a message, or its text saved in the notes file with who gave it and the date. The person in the chat may pass it on, but the evidence is still needed.
- Never send a message. Write it. The person sends it.
- If a message was already sent, do not change it. Write a new one for new questions.

Example: "How should ties be ordered? Proposed: newest first, because the sources use that order by default."

## Acceptance criteria

- [ ] Every checklist topic is answered, deferred or marked not applicable.
- [ ] No blocking question is open.
- [ ] No answer comes from a proposal that was not approved.
- [ ] Every question has an owner, and every answer from someone not in the chat has evidence.
- [ ] Every requested output exists.
