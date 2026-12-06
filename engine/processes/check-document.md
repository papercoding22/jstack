---
id: "check-document"
name: "Check Document"
description: "Check a document against a list of criteria and fix the gaps that can be fixed"
version: 2
status: draft
needsPerson: false
delegate: true
---

# Check Document

> Purpose: define how to check a document against criteria and fix what can be fixed without new decisions.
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

Check the document against each criterion, fix what is only a writing gap, and report every criterion as pass or fail with evidence.

## Background Context

The person who writes a document is the worst person to check it. A separate pass with a fixed list finds gaps before a person has to review. This process checks. [write-document](write-document.md) writes.

## Inputs and outputs

The task gives a value for each name.

| Type | Name | Required | Description |
|---|---|---|---|
| Input | document | yes | The document to check |
| Input | criteria | yes | The conditions the document must meet, each checkable as pass or fail |
| Input | template | no | The template the document was written from, to check its sections |
| Output | document | yes | The document, with any fixes |
| Output | checkResult | yes | One row per criterion: pass or fail, with evidence. Recorded in the Result of the process handoff |

## Steps

Record the start and result of each step in the process handoff.

| ID | Step | Result |
|---|---|---|
| structure | If `template` is given, check that the document has every section | Missing sections found |
| check | Check each criterion. Mark it pass or fail and note the evidence | Draft `checkResult` |
| fix | Fix a failure only when the fix needs no new information. Otherwise add it to the open questions or leave it marked fail | Fixed `document` |
| recheck | Check again every criterion that failed or was fixed | Final `checkResult` |

## Rules

- Check every criterion, one by one. Do not stop at the first failure.
- Evidence is a section, an item ID or a short quote, not "looks fine".
- Fix wording, missing sections and missing sources when the information is already known. Do not invent content.
- If a fix needs a decision or new information, do not fix it. Record it as an open question.
- A failed criterion stays failed until the recheck passes.
- Do not approve the document. A person does.
- Never ask a person. Record what needs a decision as an open question. If you cannot go on, set the status to `waiting_for_input`, keep the question in the handoff and stop.

Example: "Each acceptance criterion can be checked as pass or fail: fail. AC-4 says 'works well'. Fixed: rewritten with a result that can be checked."

## Acceptance criteria

- [ ] Every criterion has a result and evidence.
- [ ] Every fix was rechecked.
- [ ] No fix added content without a source.
- [ ] Every remaining failure is listed as an open question or marked fail.
