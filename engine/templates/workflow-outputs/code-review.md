---
featureId: "{{feature-folder-name}}"
status: draft                       # draft | complete (every blocking finding is fixed)
---

<!--
How to fill this in:
- Write it from the diff, the spec, the plan and the test plan. Do not write from memory.
- Blocking: breaks an acceptance criterion, goes against the plan, breaks a repository rule, or leaves a bug a user would notice. Everything else is minor.
- Every finding names the file and line, what is wrong, why it matters and what it breaks.
- When a finding is fixed, set its Status to fixed and add the commit.
- Do not invent findings. If there are none, write "None." in the table.
-->

# {{Feature Name}} Code Review

> Purpose: record what the review of the {{Feature Name}} changes found and what was done about it.
>
> Owner: {{name}} | Last reviewed: {{YYYY-MM-DD}}

## Table of Contents

- [TL;DR](#tldr)
- [Background Context](#background-context)
- [Scope reviewed](#scope-reviewed)
- [Findings](#findings)

## TL;DR

{{How many findings, how many are blocking, and how many are fixed, in 1-3 sentences.}}

## Background Context

{{Only what the reader needs: the branch reviewed and the documents it was compared with.}}

## Scope reviewed

| Item | Value |
|---|---|
| Branch | {{feature/feature-id}} |
| Commits reviewed | {{number, from base commit to head}} |
| Files changed | {{number}} |
| Files outside the plan | {{paths, or "None."}} |
| Acceptance criteria without code or test | {{AC IDs, or "None."}} |

## Findings

| ID | Severity | Where | Finding | Breaks | Status | Fixed in |
|---|---|---|---|---|---|---|
| F-1 | {{blocking or minor}} | {{file and line}} | {{what is wrong and why it matters}} | {{AC ID, plan item or repository rule}} | {{open, fixed or deferred}} | {{short hash, or "-"}} |
