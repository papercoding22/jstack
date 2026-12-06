---
id: "03-prepare-pull-request"
name: "Prepare Pull Request"
description: "Run the final checks and write the pull request text"
sequence: 3
status: draft
requiresApproval: true
rounds: false
---

# Prepare Pull Request

> Purpose: define stage 3 of the Review and Deliver phase.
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

The stage runs the repo checks once more after the last change, then writes `pull-request.md`: a summary of the review, the manual checks and the final checks, with the title and description of the pull request.

## Background Context

Fixes made in this phase can change the results of the checks. Running them last shows the real state of the branch that you will push. The text is written for someone who reads the repository, not for this tool, so it carries no work item or criteria IDs.

## Goal

You have a branch that you can push and pull request text that you can paste.

## Inputs and outputs

| Type | Item | Description |
|---|---|---|
| Input | `03-implement/01-prepare-workspace/workspace-setup.md` | The branch, check commands and baseline |
| Input | `04-deliver/01-review-code/code-review.md` | The review findings |
| Input | `04-deliver/02-run-manual-checks/manual-check-results.md` | The manual check results |
| Input | `03-implement/02-implement-work-items/implementation-summary.md` | What was built |
| Output | `04-deliver/03-prepare-pull-request/pull-request.md` | In the stage folder of the feature, written from [the template](../../../../templates/workflow-outputs/pull-request.md) |

## Processes

Each task is carried out by exactly one process.

| ID | Name | Description | Depends on | Repeat for | Process | Role |
|---|---|---|---|---|---|---|
| run-final-checks | Run Final Checks | Run the repo checks after the last change and compare them with the baseline | none | none | [run-checks](../../../../processes/run-checks.md) | none |
| write-pull-request | Write Pull Request | Fill in [the template](../../../../templates/workflow-outputs/pull-request.md) with the results and the pull request text | run-final-checks | none | [write-document](../../../../processes/write-document.md) | none |
| check-pull-request | Check Pull Request | Check the file is complete and the text is clean | write-pull-request | none | [check-document](../../../../processes/check-document.md) | none |

## Process inputs and outputs

A process is reusable. The task gives it the context for this stage. The output is `04-deliver/03-prepare-pull-request/pull-request.md`, created from [the template](../../../../templates/workflow-outputs/pull-request.md). `run-final-checks` creates it and fills the Final checks table. `write-pull-request` fills the rest.

### run-final-checks

| Name | Value |
|---|---|
| `repo` | `<repo>`, on the branch in `workspace-setup.md` |
| `commands` | The Check commands table of `workspace-setup.md` |
| `baseline` | The Baseline table of `workspace-setup.md` |
| `results` | The Final checks table of `pull-request.md`, in the Now column |
| `comparison` | The Final checks table of `pull-request.md`, in the Baseline and Comparison columns |

### write-pull-request

| Name | Value |
|---|---|
| `knownInformation` | `feature-spec.md`, `implementation-summary.md`, `code-review.md`, `manual-check-results.md`, `workspace-setup.md`, and the branch, base branch and commit count from git (read only). Keep the Final checks table as `run-final-checks` wrote it |
| `template` | [pull-request.md](../../../../templates/workflow-outputs/pull-request.md) |
| `document` | `04-deliver/03-prepare-pull-request/pull-request.md` |

### check-pull-request

| Name | Value |
|---|---|
| `document` | `04-deliver/03-prepare-pull-request/pull-request.md` |
| `criteria` | Every section is present; the counts match `code-review.md` and `manual-check-results.md`; no blocking finding is open; no final check is worse than the baseline unless a person agreed; deferred findings and checks appear under "Not done or not checked"; every API need with `Contract: draft` appears there too, saying the backend has not confirmed it and naming the checks that ran on mock data; the title and description contain no work item, finding, check or criteria ID and no mention of jstack, the engine, a workflow or an AI tool; the push command is correct for the branch |
| `template` | [pull-request.md](../../../../templates/workflow-outputs/pull-request.md) |
| `checkResult` | Recorded in the Result of the process handoff |

## Rules

- The agent never pushes and never opens the pull request. It writes the text and the push command. You do the rest.
- If a final check is worse than the baseline, ask you before going on: fix it, or accept it with your name on it.
- Say plainly what is not done or not checked. Do not hide a deferred item.
- List every API need with `Contract: draft` under "Not done or not checked": the backend has not confirmed it, and the checks that use it ran on mock data.

## Human approval

Required. You review `pull-request.md`: the review result, the manual check result, the final checks and the pull request text. On approval, the agent sets `status: approved`, `approvedBy` and `approvedAt` in `pull-request.md`. If you ask for changes, the agent makes them, updates the file and asks again. After approval, you push the branch and open the pull request. Stage 4 starts after approval.

## Rounds

Not used.

## Exit criteria

- [ ] The final checks are recorded and compared with the baseline.
- [ ] `pull-request.md` has every section of the template.
- [ ] You approved `pull-request.md`.
- [ ] The title and description are free of IDs and tool names.
- [ ] Every deferred item is listed under "Not done or not checked".
- [ ] Every API need with `Contract: draft` is listed under "Not done or not checked".
