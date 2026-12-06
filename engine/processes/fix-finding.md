---
id: "fix-finding"
name: "Fix Finding"
description: "Fix one review finding in a repository, check it against a baseline and commit it"
version: 1
status: draft
needsPerson: true
delegate: false
---

# Fix Finding

> Purpose: define how to fix one finding from a review and leave the fix checked and committed.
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

Read the finding, make the smallest change that fixes it, add or update the test that would have caught it, run the checks against the baseline and make one commit.

## Background Context

A finding is a problem the review found in code that was already committed. The fix is a new commit on the same branch. Earlier commits are never rewritten, so the history stays honest and the reviewer can see what changed after the review. A retry is a new attempt that continues from the work already on the branch.

## Inputs and outputs

The task gives a value for each name.

| Type | Name | Required | Description |
|---|---|---|---|
| Input | repo | yes | The repository and the branch to work on |
| Input | finding | yes | The finding to fix: place, what is wrong and what it breaks |
| Input | commands | yes | The checks to run: a name and a command each |
| Input | baseline | yes | The starting results of those checks |
| Input | commitStyle | yes | How to write the commit message |
| Output | changes | yes | The files changed and the commit made |
| Output | checkResults | yes | The check results, compared with the baseline |
| Output | findingStatus | yes | The finding marked `fixed`, with the commit |

## Steps

Record the start and result of each step in the process handoff.

| ID | Step | Result |
|---|---|---|
| orient | Read `finding` and the code around it. On a retry, read the handoff of the failed attempt and the current changes | Understanding of the problem |
| fix | Make the smallest change that removes the problem | Code changed |
| test | Add or update an automated test that fails without the fix. If one is not possible, record why | Test written |
| verify | Run `commands` and compare each result with `baseline` | `checkResults` |
| commit | If the checks are no worse than the baseline, make one commit that follows `commitStyle` | `changes` |
| record | Mark the finding `fixed` in its document with the commit hash | `findingStatus` |

## Rules

- Fix only this finding. Do not clean up other things on the way.
- If the fix needs a change to the spec or the plan, stop and ask a person.
- A check worse than the baseline is a failed attempt. Do not commit. Set the status to `failed` and record what failed.
- Never skip, delete or weaken a test to make a check pass.
- The commit message describes the change for a reader of the repository. Never put finding, work item or criteria IDs, or the name of this tool or the process in it.
- Make a local commit only. Never push, amend, rebase or force anything.
- If the person leaves, set the status to `waiting_for_input` and keep the question in the handoff.

Example commit message: "Keep the price sort when the page changes".

## Acceptance criteria

- [ ] The change removes the problem the finding describes and nothing else.
- [ ] A test covers it, or the reason there is none is recorded.
- [ ] Each check is no worse than the baseline.
- [ ] One commit exists and its message follows `commitStyle`.
- [ ] The finding is marked `fixed` with the commit.
- [ ] Nothing was pushed.
