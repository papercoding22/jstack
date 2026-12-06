---
id: "review-changes"
name: "Review Changes"
description: "Review the changes on a branch against the spec, the plan and the test plan, and record findings"
version: 2
status: draft
needsPerson: false
delegate: true
---

# Review Changes

> Purpose: define how to review the whole set of changes on a branch and record what is wrong with it.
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

Read the full diff of the branch, compare it with what was agreed, and record each problem as a finding that is either blocking or minor. Change nothing.

## Background Context

Each change was checked on its own while it was made. A review of the whole diff finds what single checks miss: a criterion that no code satisfies, a file nobody planned, a test that does not test the behavior, or a pattern the repository does not use. Fixing is another task, so the review stays read-only and a person can trust that it did not change what it judges.

## Inputs and outputs

The task gives a value for each name.

| Type | Name | Required | Description |
|---|---|---|---|
| Input | repo | yes | The repository, the branch and the base commit |
| Input | spec | yes | The approved feature spec, with its acceptance criteria |
| Input | plan | yes | The approved implementation plan |
| Input | testPlan | yes | The approved test plan |
| Input | summary | yes | The implementation summary |
| Input | findingsDocument | yes | The file to record the findings in, made from its template |
| Output | findings | yes | One row per finding: where, what, why and whether it is blocking |

## Steps

Record the start and result of each step in the process handoff.

| ID | Step | Result |
|---|---|---|
| read | Read the full diff from the base commit to the head of the branch, file by file | Understanding of the change |
| coverage | For each acceptance criterion in `spec`, find the code and the test that satisfy it | Criteria without code or test |
| scope | Compare the changed files with the files in `plan`. List any that are not in it | Out-of-plan files |
| quality | Look for bugs, missing states (loading, empty, error), unreachable code, leftover debug code, and patterns the repository does not use | Quality problems |
| record | Write each problem as a finding in `findingsDocument` and mark it blocking or minor | `findings` |

## Rules

- Read only. Do not edit code, run formatters or commit.
- A finding is **blocking** if the code breaks an acceptance criterion, goes against the plan, breaks a rule of the repository, or leaves a bug a user would notice. Everything else is **minor**.
- Every finding names the file and line, says what is wrong and why it matters, and names the criterion or rule it breaks.
- Do not record preferences about style that the repository does not enforce.
- If there are no findings, say so in the document. Do not invent any.
- If the spec and the code disagree on behavior, record it as a blocking finding. Do not decide which one is right.
- Never ask a person. A later task asks questions. If you cannot go on, set the status to `waiting_for_input`, keep the question in the handoff and stop.

Example finding: "F-2, blocking, `ProductListPage.tsx` line 88. The sort is dropped when the page changes. AC-9 says it must stay."

## Acceptance criteria

- [ ] Every acceptance criterion was looked at, and each one without code or test is a finding.
- [ ] Every changed file outside the plan is listed.
- [ ] Every finding has a place, a reason and a severity.
- [ ] Nothing in the repository was changed.
