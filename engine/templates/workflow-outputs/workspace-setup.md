---
featureId: "{{feature-folder-name}}"
status: draft                       # draft | complete (branch created and baseline recorded)
---

<!--
How to fill this in:
- Record the branch the work is done on and the state of the repo's own checks before any change.
- The baseline is what later checks are compared with. A failure that is already in the baseline is not blamed on the new work.
- Check commands come from codebase-findings.md. If it records none, ask a person and record the answer here.
- If the baseline is red, record who decided how to proceed.
-->

# {{Feature Name}} Workspace Setup

> Purpose: record the branch and the starting state of the repo checks for the {{Feature Name}} feature.
>
> Owner: {{name}} | Last reviewed: {{YYYY-MM-DD}}

## Table of Contents

- [TL;DR](#tldr)
- [Background Context](#background-context)
- [Branch](#branch)
- [Check commands](#check-commands)
- [Baseline](#baseline)

## TL;DR

{{The branch name, and whether the baseline checks pass, in 1-3 sentences.}}

## Background Context

{{Only what the reader needs to understand the rest: which repo and which approved plan the work follows.}}

## Branch

| Item | Value |
|---|---|
| Repo | {{repos/app-id}} |
| Branch | {{feature/feature-id}} |
| Base branch | {{branch}} |
| Base commit | {{short hash}} |

## Check commands

| Name | Command | Source |
|---|---|---|
| {{lint, type check or test}} | {{command}} | {{finding ID in codebase-findings.md, or "Answer: name, date"}} |

## Baseline

Results on the clean branch, before any change.

| Check | Result | Failures | Notes |
|---|---|---|---|
| {{name}} | {{pass or fail}} | {{number, or 0}} | {{short summary, or "None."}} |

**If a check fails:** {{who decided how to proceed, and what they decided, or "Not applicable: all pass."}}
