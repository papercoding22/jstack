---
id: "write-document"
name: "Write Document"
description: "Write a document from a template using only information that has a source"
version: 1
status: draft
needsPerson: false
delegate: false
---

# Write Document

> Purpose: define how to write a document from a template using only information that has a source.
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

Copy the template, fill every section from the known information, give every item a source and list what is still open.

## Background Context

A document written from memory or guesswork looks complete but cannot be checked. Tying each item to a source keeps the document honest and shows what is missing. This process writes. [check-document](check-document.md) checks.

## Inputs and outputs

The task gives a value for each name.

| Type | Name | Required | Description |
|---|---|---|---|
| Input | knownInformation | yes | Findings and answers to write from, each with its source |
| Input | template | yes | The template to copy |
| Output | document | yes | The finished document, saved where the task says |

## Steps

Record the start and result of each step in the process handoff.

| ID | Step | Result |
|---|---|---|
| copy | Copy `template` to the place the task names | Empty document |
| fill | Fill each section from `knownInformation`. Give every item its source | Filled sections |
| complete | For a section with nothing to write, write why. For an item the template needs but no source covers, add it marked `Proposed` | No empty section |
| open | List unanswered questions, with who answers each, and mark each as blocking or not | Open questions |
| save | Set the header status to draft and save the file | `document` |

## Rules

- Every item has a source. A source is an ID or an answer with who gave it and when.
- Keep every section of the template. If one does not apply, write "Not applicable" and the reason.
- Do not add content that no source or answer supports. The one exception is an item marked `Proposed`, which a person confirms later.
- Do not choose between conflicting sources. Record the conflict as an open question.
- Do not approve the document. A person does.

Example: "Sorting covers all products. (Source: Q-3)"

## Acceptance criteria

- [ ] The document has every section of the template.
- [ ] Every item has a source or is marked `Proposed`.
- [ ] Open questions are listed with their blocking status.
- [ ] No content contradicts `knownInformation`.
