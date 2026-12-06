---
id: "handle-comment"
name: "Handle Comment"
description: "Decide what one review comment asks for, then fix it with a commit or draft a reply"
version: 1
status: draft
needsPerson: true
delegate: false
---

# Handle Comment

> Purpose: define how to handle one review comment on a branch: fix it, or draft a reply.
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

Work out whether the comment asks for a change, asks a question, or disagrees. Fix a change request with one commit. Draft a reply for the others. Ask the person when the comment is unclear.

## Background Context

A reviewer's comment is not always a request. Some ask why, some suggest, and some are wrong. Treating every comment as a change makes the code worse and the history noisy. A comment also never overrides the approved spec or plan, so a change that goes against them is raised with the person. The agent drafts replies, and the person posts them.

## Inputs and outputs

The task gives a value for each name.

| Type | Name | Required | Description |
|---|---|---|---|
| Input | repo | yes | The repository and the branch to work on |
| Input | comment | yes | The comment to handle: who wrote it, where, and the text |
| Input | context | yes | The spec, plan and test plan, to check the comment against |
| Input | commands | yes | The checks to run after a fix |
| Input | baseline | yes | The starting results of those checks |
| Input | commitStyle | yes | How to write the commit message |
| Output | outcome | yes | The type of the comment and what was done |
| Output | changes | when a fix was made | The files changed and the commit |
| Output | reply | when a reply is needed | A draft reply for the person to post |

## Steps

Record the start and result of each step in the process handoff.

| ID | Step | Result |
|---|---|---|
| orient | Read `comment` and the code it points to. On a retry, read the failed attempt and the current changes | Understanding |
| classify | Decide the type: `change` (asks for a change), `question` (asks why or how), `disagreement` (the comment seems wrong or goes against the spec or plan), or `unclear` | Type |
| ask | If the type is `unclear`, or a change would go against `context`, ask the person what to do. Wait | Decision |
| fix | For `change`: make the smallest change that does what is asked, and add or update a test if one can catch it | Code changed |
| verify | Run `commands` and compare each result with `baseline` | Check results |
| commit | If the checks are no worse than the baseline, make one commit that follows `commitStyle` | `changes` |
| reply | For `question` and `disagreement`, and for a `change` that deserves an answer, write a short, polite draft reply. Give the reason and point to the spec or plan if needed | `reply` |
| record | Write the type, outcome, commit and reply in the row of the comment | `outcome` |

## Rules

- One comment, one outcome. Do not handle other comments.
- Never change the spec or the plan because of a comment. If the comment is right and they are wrong, stop and ask.
- A check worse than the baseline is a failed attempt. Do not commit. Set the status to `failed` and record what failed.
- Never skip, delete or weaken a test to make a check pass.
- A reply is only a draft. Never post or send it. The person posts it.
- The commit message describes the change for a reader of the repository. Never put comment, work item or criteria IDs, a reviewer's name, or the name of this tool or the process in it.
- Make a local commit only. Never push, amend, rebase or force anything.
- If the person leaves, set the status to `waiting_for_input` and keep the question in the handoff.

Example reply draft: "The sort is kept in the URL on purpose, so a shared link opens in the same order. I can move it to local state if you prefer."

## Acceptance criteria

- [ ] The comment has a type and an outcome.
- [ ] A fix has one commit, with checks no worse than the baseline.
- [ ] A question or disagreement has a draft reply.
- [ ] An unclear comment was raised with the person.
- [ ] Nothing was posted or pushed.
