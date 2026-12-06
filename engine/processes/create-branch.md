---
id: "create-branch"
name: "Create Branch"
description: "Create a local branch in a repository to work on"
version: 1
status: draft
needsPerson: true
delegate: false
---

# Create Branch

> Purpose: define how to create a local branch for a piece of work in a repository.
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

Check the repository is clean, create a local branch from the base, and record the branch and the base commit. Never push.

## Background Context

Work done on the wrong branch, or on top of unsaved changes, is hard to review and hard to undo. A separate branch keeps the work reviewable and the base untouched. The person pushes the branch. This process only creates it locally.

## Inputs and outputs

The task gives a value for each name.

| Type | Name | Required | Description |
|---|---|---|---|
| Input | repo | yes | The repository: its path, current branch and commit |
| Input | branchName | yes | The name of the branch to create |
| Input | baseBranch | no | The branch to start from. If not given, the current branch |
| Output | branch | yes | The branch name, the base branch and the base commit |

## Steps

Record the start and result of each step in the process handoff.

| ID | Step | Result |
|---|---|---|
| check | Check that the working tree has no uncommitted changes, and whether `branchName` already exists | State of the repo |
| ask | If there are uncommitted changes, or the branch exists, ask the person what to do. Wait | Decision |
| create | Create `branchName` from the base and switch to it. If the branch exists and the person agreed, switch to it | Branch checked out |
| record | Save the branch, the base branch and the base commit | `branch` |

## Rules

- Create a local branch only. Never push, pull, fetch, reset, stash, delete or rebase.
- Never discard or move uncommitted changes. Ask.
- If the branch exists, ask. A resumed run may need to reuse it.
- If the person leaves, set the status to `waiting_for_input` and keep the question in the handoff.

Example: "The branch `feature/add-price-sort-product-list` exists. Reuse it, or choose another name?"

## Acceptance criteria

- [ ] The branch exists locally and is checked out.
- [ ] The base branch and base commit are recorded.
- [ ] No uncommitted change was lost.
- [ ] Nothing was pushed.
