---
id: "04-address-review-feedback"
name: "Address Review Feedback"
description: "Turn review comments into fix commits and draft replies until the pull request is merged"
sequence: 4
status: draft
requiresApproval: false
rounds: true
---

# Address Review Feedback

> Purpose: define stage 4 of the Review and Deliver phase.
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
- [Human approval](#human-approval)
- [Rounds](#rounds)
- [Exit criteria](#exit-criteria)

## TL;DR

The stage waits for review comments on your pull request. For each batch, it fixes the comments that ask for changes and drafts replies to the rest. It repeats in rounds until you say the pull request is merged.

## Background Context

You open the pull request from the approved text, and your reviewers comment. The comments are outside the workflow, so you bring them. Reviews often take several rounds, and a run can wait days between them, so the stage uses rounds. Each round handles one batch. The run is saved, so it survives a restart while it waits.

## Goal

Every review comment has an outcome, and the pull request is merged.

## Inputs and outputs

| Type | Item | Description |
|---|---|---|
| Input | The review comments | Pasted by you in chat or in a file under `assets/` |
| Input | `01-define-feature/03-write-spec/feature-spec.md`, `02-plan-implementation/02-write-plan/implementation-plan.md`, `02-plan-implementation/03-plan-tests/test-plan.md` | To check each comment against what was agreed |
| Input | `03-implement/01-prepare-workspace/workspace-setup.md` | The check commands and the baseline |
| Output | `04-deliver/04-address-review-feedback/review-feedback.md` | In the stage folder of the feature, written from [the template](../../../../templates/workflow-outputs/review-feedback.md) |
| Output | One commit for each fixed comment | On the feature branch in `repos/<app-id>` |

## Processes

Each task is carried out by exactly one process. The tasks run once in each round.

| ID | Name | Description | Depends on | Repeat for | Process | Role |
|---|---|---|---|---|---|---|
| collect-comments | Collect Comments | Ask you for the review comments and record one row for each | none | none | [collect-comments](../../../../processes/collect-comments.md) | none |
| handle-comment | Handle Comment | Fix one comment with a commit, or draft a reply | collect-comments | Comments of the current round in `04-deliver/04-address-review-feedback/review-feedback.md` | [handle-comment](../../../../processes/handle-comment.md) | senior-frontend |
| run-round-checks | Run Round Checks | Run the repo checks after the fixes and compare them with the baseline | handle-comment | none | [run-checks](../../../../processes/run-checks.md) | none |
| check-feedback | Check Feedback | Check the file is complete and fix gaps | run-round-checks | none | [check-document](../../../../processes/check-document.md) | none |

## Process inputs and outputs

A process is reusable. The task gives it the context for this stage. For `handle-comment`, `<item-id>` is the comment the run is on, such as `C-1`. The output is `04-deliver/04-address-review-feedback/review-feedback.md`, created from [the template](../../../../templates/workflow-outputs/review-feedback.md) in round 1 and added to in every later round.

### collect-comments

| Name | Value |
|---|---|
| `request` | "Paste the review comments on your pull request, in this chat or in a file under `assets/`. Say 'none' if there are none yet, or 'merged' if the pull request is merged." |
| `document` | `04-deliver/04-address-review-feedback/review-feedback.md` |
| `table` | The Comments table of `review-feedback.md`: ID, Round, From, Where and Comment |
| `idPrefix` | `C` |
| `comments` | The new rows of the Comments table |

### handle-comment

| Name | Value |
|---|---|
| `repo` | `repos/<app-id>`, on the branch in `workspace-setup.md` |
| `comment` | The row of `<item-id>` in the Comments table of `review-feedback.md` |
| `context` | `feature-spec.md`, `implementation-plan.md` and `test-plan.md` |
| `commands` | The Check commands table of `workspace-setup.md` |
| `baseline` | The Baseline table of `workspace-setup.md` |
| `commitStyle` | The commit message convention in `02-plan-implementation/01-explore-codebase/codebase-findings.md`. If none is recorded, one short sentence in the imperative that says what the commit changes. The message never contains a comment ID, a work item ID, an acceptance criterion ID, a reviewer's name or the name of jstack, the engine, a workflow or an AI tool |
| `outcome` | The Type, Outcome and Commit columns of the row of `<item-id>` |
| `changes` | The Result of the process handoff |
| `reply` | The Replies to post table of `review-feedback.md` |

### run-round-checks

| Name | Value |
|---|---|
| `repo` | `repos/<app-id>`, on the branch in `workspace-setup.md` |
| `commands` | The Check commands table of `workspace-setup.md` |
| `baseline` | The Baseline table of `workspace-setup.md` |
| `results` | New rows in the Checks after each round table of `review-feedback.md`, for this round |
| `comparison` | The Comparison column of the same rows |

### check-feedback

| Name | Value |
|---|---|
| `document` | `04-deliver/04-address-review-feedback/review-feedback.md` |
| `criteria` | Every section is present; every comment of this round has a type and an outcome; every fixed comment has a commit; every question or disagreement has a draft reply; the round has a row in Rounds and in Checks after each round; no check is worse than the baseline unless a person agreed; earlier rounds are unchanged |
| `template` | [review-feedback.md](../../../../templates/workflow-outputs/review-feedback.md) |
| `checkResult` | Recorded in the Result of the process handoff |

## Rules

- Handle comments one at a time, in the order of the table. One commit for each fixed comment.
- A comment never changes the spec or the plan. If one should, stop and ask you. If you agree, follow the orchestrator rule for changing an approved output. See [orchestrator.md](../../../../orchestrator.md).
- The agent only drafts replies. You post them and you push the branch.
- A failed fix gets a new attempt, up to 2 retries. After that, ask you.
- Never push, amend, rebase or force anything.

## Human approval

Not required.

## Rounds

A round starts when you have a batch of comments. The orchestrator runs the four tasks, then asks you: **another round, or is the pull request merged?**

- **Another round:** the tasks run again as the next round. Comment IDs keep counting. Earlier rounds are not changed.
- **Merged:** the stage is complete. The agent sets `status: complete` and the Result table in `review-feedback.md`.
- If there are no comments yet, say "none". The round completes with no items, and the orchestrator asks again later.

## Exit criteria

- [ ] Every comment of every round has a type and an outcome.
- [ ] Every comment that asks for a change is fixed with a commit, or you agreed to defer it.
- [ ] Every check is no worse than the baseline after the fixes, or you agreed to the difference.
- [ ] You said the pull request is merged.
- [ ] `review-feedback.md` has `status: complete`.
