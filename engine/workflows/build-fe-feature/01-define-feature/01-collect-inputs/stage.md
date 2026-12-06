---
id: "01-collect-inputs"
name: "Collect Inputs"
description: "Gather the sources and agree what to read"
sequence: 1
status: draft
requiresApproval: false
rounds: false
---

# Collect Inputs

> Purpose: define stage 1 of the Define Feature phase.
>
> Owner: Trung | Last reviewed: 2026-12-06

## Table of Contents

- [TL;DR](#tldr)
- [Background Context](#background-context)
- [Goal](#goal)
- [Inputs and outputs](#inputs-and-outputs)
- [Processes](#processes)
- [Process inputs and outputs](#process-inputs-and-outputs)
- [Rules](#rules)
- [Exit criteria](#exit-criteria)

## TL;DR

The stage lists every source, checks the agent can open each one and agrees which parts to read. The result is `feature-sources.md`.

## Background Context

Sources such as designs and documents are often large. Agreeing the focus first keeps later reading small and relevant. This is the first [stage](../../../../docs/workflow-entities/stage.md) of the [Define Feature phase](../phase.md).

## Goal

Every source is reachable, and you and the agent agree which parts matter for this feature.

## Inputs and outputs

| Type | Item | Description |
|---|---|---|
| Input | Confluence spec and Figma design links | Given in chat or `notes.md` |
| Input | Short idea, ticket, Jira and API doc links (optional) | In chat, `notes.md` or `assets/` |
| Output | `01-define-feature/01-collect-inputs/feature-sources.md` | In the stage folder of the feature, written from [the template](../../../../templates/workflow-outputs/feature-sources.md) |

## Processes

Each task is carried out by exactly one process.

| ID | Name | Description | Depends on | Repeat for | Process | Role |
|---|---|---|---|---|---|---|
| register-sources | Register Sources | List every source and check the agent can open it | none | none | [register-sources](../../../../processes/register-sources.md) | none |
| set-focus | Set Focus | Search the sources for the feature's terms, propose the passages to read, then apply your corrections | register-sources | none | [set-focus](../../../../processes/set-focus.md) | none |

## Process inputs and outputs

A process is reusable. The task gives it the context for this stage. The output is `01-define-feature/01-collect-inputs/feature-sources.md`. `register-sources` creates it from [the template](../../../../templates/workflow-outputs/feature-sources.md) and fills the Sources table. `set-focus` fills the Search terms and Focus tables, the confirmation in the header, and the TL;DR and Background Context.

### register-sources

| Name | Value |
|---|---|
| `sourceHints` | The Confluence and Figma links, and the short idea, ticket, Jira and API doc links, given in chat or `notes.md`, plus files in `assets/` |
| `notesFile` | `notes.md` in the feature folder |
| `versionMethod` | Confluence: the page version number. Figma: `per passage`, because the file has no version the agent can read. A file in this repository, such as `notes.md` or a file in `assets/`: the latest git commit of the file, or `uncommitted` |
| `sources` | The Sources table of `feature-sources.md` |

### set-focus

| Name | Value |
|---|---|
| `sources` | The result of `register-sources`. For a Figma source, outline it with `get_metadata`: without a node ID for the list of pages, then with each page's node ID for its frame and layer names. In Figma, a search hit is a frame or layer name that contains a term |
| `purpose` | Build the feature this folder is for, as named in `notes.md`, the ticket or the spec |
| `fingerprintMethod` | For a Figma frame: call `get_metadata` with the frame's node ID. Save the output as `01-define-feature/01-collect-inputs/design-snapshots/<node-id>.xml`, with `:` in the node ID written as `-`. The fingerprint is the first 12 characters of the file's SHA-256 hash. Also save a screenshot of the frame from `get_screenshot` as `<node-id>.png` in the same folder, so a person can check what the design showed without opening Figma |
| `searchTerms` | Names for the feature, its screens or its fields that you gave in chat or `notes.md` |
| `terms` | The Search terms table of `feature-sources.md` |
| `focus` | The Focus table of `feature-sources.md`, then its TL;DR and Background Context |
| `confirmation` | `status: confirmed`, `confirmedBy` and `confirmedAt` in the header of `feature-sources.md` |

## Rules

- Save an idea or context given in chat to `notes.md`, with who said it and the date. List it as a source.
- Before the focus is confirmed, read only the structure of each source and the lines around each search hit: Figma page and frame names, document headings and ticket titles.
- Before any other Figma call, call `create_session` with the file key, as the Figma server instructions say.
- If a source cannot be opened, ask for an export (PDF or pasted text) in `assets/`. Wait if the source is needed.

## Exit criteria

- [ ] Every source in `feature-sources.md` is readable, or marked as not needed.
- [ ] A person has confirmed the focus, and `feature-sources.md` has `status: confirmed`.
