---
id: "set-focus"
name: "Set Focus"
description: "Agree with a person which parts of the sources to read and which to skip"
version: 3
status: draft
needsPerson: true
delegate: false
changesCode: false
---

# Set Focus

> Purpose: define how to agree which parts of the sources matter for a piece of work.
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

Search the sources for the terms of the work, propose the passages to read and the parts to skip, each with its location, a short quote and a reason, and wait for a person to confirm or correct it.

## Background Context

Sources are often large, cover many topics and are not organized by the work at hand. The details of one feature can be spread across several sections, so headings alone do not show where to look. Searching for the terms of the work finds the passages that mention it. A short agreement on those passages keeps later reading small and complete.

A **search term** is a word or phrase the work is likely to be described with, such as the name of a feature, a screen, a field or an action. A **passage** is the smallest part of a source that can be opened on its own: a section of a document, a ticket, or a frame of a design.

## Inputs and outputs

The task gives a value for each name.

| Type | Name | Required | Description |
|---|---|---|---|
| Input | sources | yes | The list of sources, each readable or not needed |
| Input | purpose | yes | What the work is for, in one or two sentences |
| Input | searchTerms | no | Terms the person already knows the work is called by |
| Input | fingerprintMethod | no | How to fingerprint a passage of a source whose version is `per passage` |
| Output | terms | yes | One row per search term: the term, where it came from, and the number of passages it was found in |
| Output | focus | yes | One row per passage: source, location, short quote, read or skip, fingerprint, and why |
| Output | confirmation | yes | Who confirmed the focus and when |

## Steps

| ID | Step | Result |
|---|---|---|
| terms | List search terms from `purpose` and `searchTerms`: names of the feature, screens, fields and actions | Draft `terms` |
| outline | For each source, list its structure: headings, page and frame names, and ticket titles | Outline of each source |
| search | Search each source for each term. For each hit, record its location and a short quote. When a source uses another name for the same thing, add it as a term and search again | Hits per source, final `terms` |
| propose | Group the hits into passages. Propose each passage to read or skip, with a reason tied to `purpose`. Also propose a part with no hit that the work still needs, such as shared rules or a glossary, and mark it "no hit" | Proposed `focus` |
| confirm | Ask the person to approve or correct it. Name the terms that were found nowhere. Apply the corrections and ask again if they change a lot | Confirmed `focus` |
| record | For each passage marked read in a source whose version is `per passage`, record its fingerprint as `fingerprintMethod` says. Record `terms`, the focus, and who confirmed it and when | `terms`, `focus` and `confirmation` |

## Rules

- Read only the outline and the lines around each hit. Do not analyze content. A later task reads the passages.
- A quote only shows why the passage matters. Keep it to one or two sentences, and never use it as a fact.
- Give each passage a location that a later task can open directly: a heading path or anchor in a document, a ticket number, or a frame or node ID in a design.
- Record a term with no hit in any source. It may point to a gap.
- If the source tools cannot search, scan the outline and say so in the handoff.
- Give a reason with every passage to read or skip.
- Reading outside the confirmed focus needs a question first. If approved, add it to `focus` with who approved and when.

Example: for a feature about sorting a product list by price, the terms are "sort", "price" and "product list". The search finds "Prices are shown with tax" under "Pricing > Display", and "Lists can be ordered by any column" under "General rules". Both are proposed to read. The "Settings" pages have no hit and are proposed to skip.

## Acceptance criteria

- [ ] Every term was searched for in every readable source, or the handoff says why not.
- [ ] Every passage to read has a location that can be opened directly.
- [ ] Every passage to read in a `per passage` source has a fingerprint, if `fingerprintMethod` was given.
- [ ] Every row has a reason.
- [ ] Every term with no hit is recorded and was shown to the person.
- [ ] A person confirmed the focus, and `confirmation` names them.
