---
featureId: "{{feature-folder-name}}"
status: draft                       # draft | approved
approvedBy: ""                      # Filled in on approval
approvedAt: ""                      # YYYY-MM-DD
---

<!--
How to fill this in:
- Build it from the spec, the implementation summary, the code review and the manual check results.
- The title and description are for a reader of the repository. Do not put work item, criteria or check IDs in them. Do not mention the engine, jstack, a workflow or an AI tool.
- Say plainly what is not done or not checked.
- If the content changes after approval, set status back to draft.
-->

# {{Feature Name}} Pull Request

> Purpose: hold the review result, the check results and the text of the pull request for the {{Feature Name}} feature.
>
> Owner: {{name}} | Last reviewed: {{YYYY-MM-DD}}

## Table of Contents

- [TL;DR](#tldr)
- [Background Context](#background-context)
- [Ready to push](#ready-to-push)
- [Review result](#review-result)
- [Manual check result](#manual-check-result)
- [Final checks](#final-checks)
- [Pull request text](#pull-request-text)

## TL;DR

{{Whether the branch is ready to push, and anything you must decide, in 1-3 sentences.}}

## Background Context

{{Only what the reader needs: the branch, the repo and the documents this sums up.}}

## Ready to push

| Item | Value |
|---|---|
| Repo | {{repo path}} |
| Branch | {{feature/feature-id}} |
| Base branch | {{branch}} |
| Commits | {{number}} |
| Push command | {{git push -u origin feature/feature-id}} |

You push the branch and open the pull request. Nothing has been pushed.

## Review result

{{Number of findings, blocking fixed, minor left open, with a link to the code review. Say "None." if there are no minor findings left.}}

## Manual check result

{{Number of checks, passed, fixed after a defect, deferred, with a link to the results.}}

## Final checks

Run after the last change, compared with the baseline.

| Check | Baseline | Now | Comparison |
|---|---|---|---|
| {{name}} | {{pass or fail}} | {{pass or fail}} | {{better, same or worse}} |

## Pull request text

**Title:** {{short sentence in the imperative}}

**Description:**

### What this changes

{{2-4 sentences for a reader of the repository.}}

### How it was checked

{{Automated tests added, checks run, and manual checks done.}}

### Not done or not checked

{{What a reviewer should know, or "Nothing." Name every API the backend has not confirmed yet, and the checks that ran on mock data.}}
