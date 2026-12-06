---
id: "04-deliver"
name: "Review and Deliver"
description: "Review the finished branch, do the manual checks and prepare the pull request text"
sequence: 4
status: draft
requiresApproval: false
---

# Review and Deliver

> Purpose: describe the fourth phase of the build-fe-feature workflow.
>
> Owner: Trung | Last reviewed: 2026-12-06

## Table of Contents

- [TL;DR](#tldr)
- [Background Context](#background-context)
- [Goal](#goal)
- [Inputs and outputs](#inputs-and-outputs)
- [Entry and exit criteria](#entry-and-exit-criteria)
- [Stages](#stages)
- [Human approval](#human-approval)

## TL;DR

The phase reviews the whole branch against the spec and plan and fixes blocking findings. You then do the manual checks with the agent guiding you. The agent then runs the final checks and writes the pull request text. You approve it, then push the branch and open the pull request yourself. Last, the agent handles the review comments in rounds until the pull request is merged.

## Background Context

This is the fourth [phase](../../../docs/workflow-entities/phase.md) of [build-fe-feature](../workflow.md). It starts from the branch built in [Implement](../03-implement/phase.md). Each change was checked on its own while it was made. This phase checks the whole result, the way a reviewer would, and prepares it for hand-over. Fixes are new commits on the same branch. Nothing is pushed by the engine, and reviewers' comments are brought by you.

## Goal

The branch is reviewed, its manual checks are done, you have pull request text that you can paste, and every review comment has an outcome until the pull request is merged.

## Inputs and outputs

Paths are relative to the feature folder, `project/<release>/<app>/<feature>/`. Each output is saved in the folder of the stage that produces it.

| Type | Item | Description |
|---|---|---|
| Input | `01-define-feature/03-write-spec/feature-spec.md` (required) | The approved spec and its acceptance criteria |
| Input | `02-plan-implementation/02-write-plan/implementation-plan.md` (required) | The approved plan |
| Input | `02-plan-implementation/03-plan-tests/test-plan.md` (required) | The approved test plan, with its manual checks |
| Input | `03-implement/01-prepare-workspace/workspace-setup.md` (required) | The branch, the check commands and the baseline |
| Input | `03-implement/02-implement-work-items/implementation-summary.md` (required) | What was built, approved |
| Input | `repos/<app-id>` (required) | The repository, on the feature branch |
| Output | `04-deliver/01-review-code/code-review.md` | The findings of the review, written from [the template](../../../templates/workflow-outputs/code-review.md) |
| Output | `04-deliver/02-run-manual-checks/manual-check-results.md` | The result of each manual check, written from [the template](../../../templates/workflow-outputs/manual-check-results.md) |
| Output | `04-deliver/03-prepare-pull-request/pull-request.md` | The review and check results and the pull request text, written from [the template](../../../templates/workflow-outputs/pull-request.md) |
| Output | `04-deliver/04-address-review-feedback/review-feedback.md` | The review comments and what was done about each, written from [the template](../../../templates/workflow-outputs/review-feedback.md) |
| Output | Fix commits on branch `feature/<feature-id>` | One local commit for each fix. Nothing is pushed |

## Entry and exit criteria

**Entry (the phase can start when):**

- [ ] `implementation-summary.md` is approved.
- [ ] The feature branch exists in `repos/<app-id>` and has the commits of every work item.

**Exit (the phase is done when):**

- [ ] Every blocking finding of the review is fixed.
- [ ] Every manual check has a final result, or you agreed to defer it.
- [ ] The final checks are no worse than the baseline, or you agreed to the difference.
- [ ] `pull-request.md` has every section of the template and its text has no work item, criteria or tool names.
- [ ] A person has approved `pull-request.md` (stage 3 asks for it).
- [ ] Every review comment of every round has an outcome.
- [ ] No blocking question is open. A question is blocking if its answer could change scope, behavior or acceptance criteria, unless a person agrees to defer it.
- [ ] You said the pull request is merged.

## Stages

Stages run in order. Stage 4 runs in rounds.

| Sequence | ID | Name | Description | Input | Output | Stage file |
|---|---|---|---|---|---|---|
| 1 | 01-review-code | Review Code | Review the whole branch and fix blocking findings | `feature-spec.md`, `implementation-plan.md`, `test-plan.md`, `implementation-summary.md`, `repos/<app-id>` | `code-review.md` | [stage.md](01-review-code/stage.md) |
| 2 | 02-run-manual-checks | Run Manual Checks | Guide you through each manual check and fix defects | `test-plan.md`, `workspace-setup.md`, `repos/<app-id>` | `manual-check-results.md` | [stage.md](02-run-manual-checks/stage.md) |
| 3 | 03-prepare-pull-request | Prepare Pull Request | Run the final checks and write the pull request text | `workspace-setup.md`, `code-review.md`, `manual-check-results.md` | `pull-request.md` | [stage.md](03-prepare-pull-request/stage.md) |
| 4 | 04-address-review-feedback | Address Review Feedback | Turn review comments into fix commits and draft replies until the pull request is merged | Review comments you paste, `workspace-setup.md` | `review-feedback.md` | [stage.md](04-address-review-feedback/stage.md) |

## Human approval

The phase has no approval of its own at the end. Stage 3, Prepare Pull Request, stops for your approval of `pull-request.md`, so that you can open the pull request. Stage 4 ends when you say the pull request is merged.
