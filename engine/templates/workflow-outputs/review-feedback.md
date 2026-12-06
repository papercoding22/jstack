---
featureId: "{{feature-folder-name}}"
status: draft                       # draft | complete (merged, and every comment is handled)
---

<!--
How to fill this in:
- One row per review comment, kept as the reviewer wrote it. IDs keep counting across rounds. Never reuse one.
- Add to the tables in each round. Never remove what earlier rounds recorded.
- Type: change, question, disagreement or unclear. Outcome: fixed, replied, deferred or ignored.
- A reply is only a draft. The person posts it.
- Set status to complete only when the person says the pull request is merged.
-->

# {{Feature Name}} Review Feedback

> Purpose: record the review comments on the {{Feature Name}} pull request and what was done about each.
>
> Owner: {{name}} | Last reviewed: {{YYYY-MM-DD}}

## Table of Contents

- [TL;DR](#tldr)
- [Background Context](#background-context)
- [Rounds](#rounds)
- [Comments](#comments)
- [Replies to post](#replies-to-post)
- [Checks after each round](#checks-after-each-round)
- [Result](#result)

## TL;DR

{{How many rounds and comments, how many fixed, replied or deferred, and whether the pull request is merged, in 1-3 sentences.}}

## Background Context

{{Only what the reader needs: which pull request and branch this is about.}}

## Rounds

| Round | Comments | Fixed | Replies drafted | Deferred |
|---|---|---|---|---|
| {{1}} | {{number}} | {{number}} | {{number}} | {{number}} |

## Comments

| ID | Round | From | Where | Comment | Type | Outcome | Commit |
|---|---|---|---|---|---|---|---|
| {{C-1}} | {{1}} | {{reviewer name}} | {{file and line, or "General"}} | {{the comment as written}} | {{change, question, disagreement or unclear}} | {{fixed, replied, deferred or ignored}} | {{short hash, or "-"}} |

## Replies to post

| Comment | Draft reply |
|---|---|
| {{C-ID, or "None."}} | {{short, polite reply}} |

## Checks after each round

| Round | Check | Baseline | Now | Comparison |
|---|---|---|---|---|
| {{1}} | {{name}} | {{pass or fail}} | {{pass or fail}} | {{better, same or worse}} |

## Result

| Item | Value |
|---|---|
| Pull request merged | {{yes with date, or "Not yet"}} |
| Comments deferred | {{C-IDs and who agreed, or "None."}} |
