---
id: "implement-work-item"
name: "Implement Work Item"
description: "Make one planned change in a repository, test it, check it against a baseline and commit it"
version: 1
status: draft
needsPerson: true
delegate: false
---

# Implement Work Item

> Purpose: define how to make one planned change in a repository and leave it tested, checked and committed.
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

Read the work item and the plan, make only that change, write its automated tests, run the checks and compare them with the baseline, then make one commit.

## Background Context

A small, reviewable change is easier to check and to undo than a large one. The plan says what each change is and which tests cover it. This process follows the plan for one item. It does not choose the approach, and it does not run the other items.

A retry is a new attempt. It continues from the work already on the branch and from what the failed attempt recorded. It does not start over.

## Inputs and outputs

The task gives a value for each name.

| Type | Name | Required | Description |
|---|---|---|---|
| Input | repo | yes | The repository and the branch to work on |
| Input | workItem | yes | The item to implement: title, what to do, files and what it satisfies |
| Input | plan | yes | The approved plan with the approach, to read for context |
| Input | tests | yes | The automated tests the test plan assigns to this item's acceptance criteria |
| Input | commands | yes | The checks to run: a name and a command each |
| Input | baseline | yes | The starting results of those checks |
| Input | commitStyle | yes | How to write the commit message |
| Output | changes | yes | The files changed and the commit made |
| Output | checkResults | yes | The check results, compared with the baseline |

## Steps

Record the start and result of each step in the process handoff.

| ID | Step | Result |
|---|---|---|
| orient | Read `workItem`, the part of `plan` it belongs to, and `tests`. On a retry, read the handoff of the failed attempt and look at the current changes on the branch | Understanding of the change |
| implement | Make the change the work item describes, in the files it lists | Code changed |
| test | Write the automated tests in `tests`. Do not write manual checks | Tests written |
| verify | Run `commands`, including the new tests, and compare each result with `baseline` | `checkResults` |
| scope | Compare the changed files with the files in `workItem`. Record any extra file and why | Scope check |
| commit | If the checks are no worse than the baseline, make one commit that follows `commitStyle` | `changes` |

## Rules

- Do only this work item. Do not start another, and do not change files outside its scope without a reason that is recorded.
- Follow the approach in `plan` and the patterns of the repository. Reuse existing code.
- A failing check is a failed attempt, not something to hide. If the checks are worse than the baseline, do not commit. Set the status to `failed` and record what failed.
- Never skip, delete or weaken an existing test to make a check pass.
- Do not change the spec or the plan. If the item cannot be done as planned, stop and ask a person.
- The commit message describes the change for a reader of the repository. Never put work item IDs, plan or criteria IDs, or the name of this tool or the process in it.
- Make a local commit only. Never push, rebase, amend an earlier commit or force anything.
- If the person leaves, set the status to `waiting_for_input` and keep the question in the handoff.

Example commit message: "Add price sorting to the product list header".

## Acceptance criteria

- [ ] The changes match `workItem`, and any extra file is recorded with a reason.
- [ ] The tests in `tests` are written and pass.
- [ ] Each check is no worse than the baseline.
- [ ] One commit exists and its message follows `commitStyle`.
- [ ] Nothing was pushed.
