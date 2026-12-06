---
id: "collect-comments"
name: "Collect Comments"
description: "Ask a person for a batch of comments and record each as one row in a table"
version: 1
status: draft
needsPerson: true
delegate: false
---

# Collect Comments

> Purpose: define how to take a batch of comments from a person and record each one as a row.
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

Ask the person to paste the comments, split them into one row each with a new ID, and confirm the list. Wait as long as the person needs.

## Background Context

Comments, such as review comments on a pull request, arrive from outside the workflow and in batches. The agent cannot see them until a person brings them. Giving each comment its own row and ID lets later tasks handle one at a time. IDs keep counting across batches, so an ID is never reused.

## Inputs and outputs

The task gives a value for each name.

| Type | Name | Required | Description |
|---|---|---|---|
| Input | request | yes | What to ask the person for, and where they can paste it: in chat or in a file |
| Input | document | yes | The file with the table, made from its template if it does not exist yet |
| Input | table | yes | The table to add rows to, and what each column means |
| Input | idPrefix | yes | The prefix of the IDs, such as `C` |
| Output | comments | yes | The rows added: one for each comment, with its ID and the round |

## Steps

Record the start and result of each step in the process handoff.

| ID | Step | Result |
|---|---|---|
| ask | Ask the person for the comments, as `request` says. Say that they can answer "none" or "merged". Set the status to `waiting_for_input` and wait | Pasted text, or "none" |
| split | Split the text into one comment each. Keep the wording of each. Note who wrote it and where, if given | List of comments |
| number | Continue the numbering after the highest ID already in `table`. Never reuse an ID | IDs |
| confirm | Show the list and ask whether it is right: nothing missing, nothing split wrongly. Wait | Confirmed list |
| record | Add one row for each comment to `table`, with the round. Update `document` | `comments` |

## Rules

- Keep each comment as it was written. Do not rephrase, merge or judge it here.
- If one pasted comment holds several separate requests, split it into several rows and say so.
- If the person says "none" or "merged", add no rows and record that in the handoff.
- The person may take days to answer. Keep the question in the handoff so the run can resume.
- Never invent a comment.

Example: "Paste the review comments, in this chat or in a file under `assets/`. Say 'none' if there are none yet."

## Acceptance criteria

- [ ] Every pasted comment has a row, with a new ID and the round.
- [ ] No ID was reused.
- [ ] The person confirmed the list.
- [ ] No comment was rephrased or judged.
