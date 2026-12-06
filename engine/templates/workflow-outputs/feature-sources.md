---
featureId: "{{feature-folder-name}}"
status: draft                       # draft | confirmed
confirmedBy: ""                     # Filled in when the focus is confirmed
confirmedAt: ""                     # YYYY-MM-DD
---

# {{Feature Name}} Sources

> Purpose: record which sources to read for the {{Feature Name}} feature, and which parts matter.
>
> Owner: {{name}} | Last reviewed: {{YYYY-MM-DD}}

## Table of Contents

- [TL;DR](#tldr)
- [Background Context](#background-context)
- [Sources](#sources)
- [Search terms](#search-terms)
- [Focus](#focus)
- [Added after confirmation](#added-after-confirmation)

## TL;DR

{{Where the key information is, in 1-3 sentences.}}

## Background Context

{{Only what the reader needs to understand the rest: the feature in one line and any hints you gave about where to look.}}

## Sources

| ID | Type | Title | Link or path | Access |
|---|---|---|---|---|
| SRC-1 | {{Figma, Jira, Confluence, API doc, note or file}} | {{title}} | {{link or path in assets/}} | {{readable, export needed or not needed}} |

## Search terms

The words this feature is described with. A term found in no passage may point to a gap.

| Term | From | Passages found |
|---|---|---|
| {{term}} | {{purpose, the person, or the source that uses this name}} | {{number, or "none"}} |

## Focus

One row per passage. Read only the rows marked `read`.

| Source | Location | Quote | Decision | Why |
|---|---|---|---|---|
| SRC-1 | {{heading path or anchor, ticket number, or frame or node ID, with a link}} | {{one or two sentences that show why it matters, or "no hit"}} | {{read or skip}} | {{why it matters, or does not matter, to this feature}} |

## Added after confirmation

Ask before reading anything outside the focus. Record each approved addition here. Write "None." if there are none.

| Source | Added part | Why | Approved by | Date |
|---|---|---|---|---|
| {{SRC-ID}} | {{part}} | {{reason}} | {{name}} | {{YYYY-MM-DD}} |
