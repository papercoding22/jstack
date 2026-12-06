---
featureId: "{{feature-folder-name}}"
status: draft                       # draft | complete (every check has a final result)
---

<!--
How to fill this in:
- One row per manual check in the test plan. Use the person's own answer for the result.
- Never mark a check passed without the person's answer.
- If a check failed, record the defect. If it was fixed, record the commit and the result of repeating the check.
-->

# {{Feature Name}} Manual Check Results

> Purpose: record the result of each manual check for the {{Feature Name}} feature.
>
> Owner: {{name}} | Last reviewed: {{YYYY-MM-DD}}

## Table of Contents

- [TL;DR](#tldr)
- [Background Context](#background-context)
- [Results](#results)
- [Defects](#defects)

## TL;DR

{{How many checks passed on the first try, how many needed a fix, and anything still failing, in 1-3 sentences.}}

## Background Context

{{Only what the reader needs: where the checks come from and how the app was run.}}

## Results

| Check | Covers | Result | Seen | Attempts |
|---|---|---|---|---|
| {{TM-1 and title}} | {{AC IDs}} | {{pass, fail or deferred}} | {{what the person saw, in short}} | {{number}} |

## Defects

| ID | Check | Defect | Fixed in | Check repeated |
|---|---|---|---|---|
| D-1 | {{TM-ID, or "None."}} | {{what was wrong}} | {{short hash, or "Not fixed"}} | {{pass, fail or "-"}} |
