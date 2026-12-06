---
id: "find-repo"
name: "Find Repo"
description: "Check that a repository is available on disk and record its branch and commit"
version: 1
status: draft
needsPerson: true
delegate: false
---

# Find Repo

> Purpose: define how to check that a repository is available and record its state.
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

Check that the repository folder exists and is a git repository, record its branch, commit and working tree state, and ask a person when it is missing. Never change it.

## Background Context

Reading code from the wrong folder, branch or commit gives wrong answers. Recording the exact state makes later findings checkable. The person clones and prepares the repository. This process only looks.

## Inputs and outputs

The task gives a value for each name.

| Type | Name | Required | Description |
|---|---|---|---|
| Input | repoPath | yes | The folder where the repository should be |
| Input | expectedBranch | no | The branch the work is based on |
| Output | repo | yes | Path, branch, commit and working tree state |

## Steps

Record the start and result of each step in the process handoff.

| ID | Step | Result |
|---|---|---|
| check | Check that `repoPath` exists and is a git repository | Found or missing |
| inspect | Record the branch, the latest commit and whether the working tree has uncommitted changes. If `expectedBranch` is given, compare | Draft `repo` |
| ask | If the folder is missing, is not a repository or is on a different branch than expected, ask the person to fix it. Wait | Fixed or decision |
| record | Save `repo` in the handoff | `repo` |

## Rules

- Only look. Do not clone, fetch, pull, check out, edit or run anything in the repository.
- Do not guess a path. If `repoPath` is missing, ask.
- Record uncommitted changes as they are. Do not hide them.
- If the person leaves, set the status to `waiting_for_input` and keep the request in the handoff.

Example: "repos/admin is missing. Please clone the admin app there."

## Acceptance criteria

- [ ] The folder exists and is a git repository.
- [ ] Branch, commit and working tree state are recorded.
- [ ] Any difference from `expectedBranch` was raised with the person.
- [ ] Nothing in the repository was changed.
