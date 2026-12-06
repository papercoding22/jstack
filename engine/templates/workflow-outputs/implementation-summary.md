---
featureId: "{{feature-folder-name}}"
status: draft                       # draft | approved
approvedBy: ""                      # Filled in on approval
approvedAt: ""                      # YYYY-MM-DD
---

<!--
How to fill this in:
- Build it from the handoffs of the implement tasks and from the git history. Do not write from memory.
- One row per work item, with the commit it produced.
- Compare checks with the baseline in workspace-setup.md.
- Record every difference from the plan, and who agreed to it.
- Manual checks from the test plan are listed, not run here.
- If the content changes after approval, set status back to draft.
-->

# {{Feature Name}} Implementation Summary

> Purpose: record what was built for the {{Feature Name}} feature and how it was checked.
>
> Owner: {{name}} | Last reviewed: {{YYYY-MM-DD}}

## Table of Contents

- [TL;DR](#tldr)
- [Background Context](#background-context)
- [Branch](#branch)
- [Work items done](#work-items-done)
- [Acceptance criteria](#acceptance-criteria)
- [Differences from the plan](#differences-from-the-plan)
- [Manual checks still to do](#manual-checks-still-to-do)
- [Open issues](#open-issues)

## TL;DR

{{How many work items are done, whether the checks are no worse than the baseline, and anything you must decide, in 1-3 sentences.}}

## Background Context

{{Only what the reader needs to understand the rest: the plan this follows and the repo.}}

## Branch

| Item | Value |
|---|---|
| Repo | {{repos/app-id}} |
| Branch | {{feature/feature-id}} |
| Commits | {{number}} |

## Work items done

| Work item | Commit | Files changed | Tests written | Checks compared with baseline | Attempts |
|---|---|---|---|---|---|
| {{WI-1 and title}} | {{short hash}} | {{paths}} | {{test files, or "None."}} | {{same, better or worse, per check}} | {{number}} |

## Acceptance criteria

| Acceptance criterion | Work item | Automated test | Result |
|---|---|---|---|
| {{AC-1}} | {{WI-ID}} | {{test ID and file, or "Manual only"}} | {{pass, fail or manual}} |

## Differences from the plan

| Difference | Why | Agreed by |
|---|---|---|
| {{what differs, or "None."}} | {{reason}} | {{name and date}} |

## Manual checks still to do

| Check | Covers |
|---|---|
| {{TM-ID and title, or "None."}} | {{AC IDs}} |

## Open issues

| ID | Issue | Blocking | Who decides |
|---|---|---|---|
| I-1 | {{issue, or "None."}} | {{yes or no}} | {{name}} |
