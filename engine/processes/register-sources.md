---
id: "register-sources"
name: "Register Sources"
description: "List every source of information and check that the agent can open it"
version: 3
status: draft
needsPerson: true
delegate: false
changesCode: false
---

# Register Sources

> Purpose: define how to list the sources of information for a piece of work and check that each one can be opened.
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

Find every source the person mentioned, give each an ID, check that the agent can open it and ask for an export when it cannot.

## Background Context

A source is anything the work will be based on: a note, a design, a document, a ticket, an API doc or a file. Finding out that a source cannot be opened is cheap now and costly after the work has started.

## Inputs and outputs

The task gives a value for each name.

| Type | Name | Required | Description |
|---|---|---|---|
| Input | sourceHints | yes | What the person gave: text, links and files, with where each can be found |
| Input | notesFile | no | The file where ideas and context given in chat are saved |
| Input | versionMethod | no | How to find the version of each type of source |
| Output | sources | yes | One row per source: ID, type, title, a stable address, the version, the date it was read, and access |

## Steps

| ID | Step | Result |
|---|---|---|
| collect | Gather every source in `sourceHints`. Save context given in chat to `notesFile`, with who said it and the date, and list that file as a source | Raw list |
| identify | Give each source an ID, a type, a title and a stable address. Prefer an ID that does not change when the title does, such as a page ID or a file key | Rows without access |
| check | Try to open each source. Read only enough to confirm it opens. Set access to `readable`, `export needed` or `not needed`. For a readable source, record its version as `versionMethod` says, and the date | `sources` with access and versions |
| ask | For each source with `export needed`, ask for an export, such as a PDF or pasted text. Wait if the source is needed | Exports or a decision |

## Rules

- Do not analyze content here. Opening a source is only a check.
- Give each source one ID that never changes, such as `SRC-1`.
- Do not guess the content of a source that cannot be opened.
- Do not guess a version. If the tools do not give one, write `none` and say so in the handoff.
- A person decides that a source is `not needed`. Record who.

Example: a Figma link that needs a sign-in is `export needed`. Ask for exported images.

## Acceptance criteria

- [ ] Every source in `sourceHints` has a row in `sources`.
- [ ] Every source is `readable` or `not needed`.
- [ ] Every readable source has an address, a version or `none`, and a date.
- [ ] No source was guessed.
