---
featureId: "{{feature-folder-name}}"
status: draft                       # draft | approved
approvedBy: ""                      # Filled in on approval
approvedAt: ""                      # YYYY-MM-DD
---

<!--
How to fill this in:
- Map every acceptance criterion in the feature spec to at least one check.
- Use the test tools and folders the repo already has. Do not add a tool without asking.
- Automated checks name a level and a file path. Manual checks have steps and an expected result.
- Keep every section. If one does not apply, write "Not applicable: reason".
- If the content changes after approval, set status back to draft.
-->

# {{Feature Name}} Test Plan

> Purpose: define how each acceptance criterion of the {{Feature Name}} feature will be checked.
>
> Owner: {{name}} | Last reviewed: {{YYYY-MM-DD}}

## Table of Contents

- [TL;DR](#tldr)
- [Background Context](#background-context)
- [Coverage](#coverage)
- [Automated tests](#automated-tests)
- [Manual checks](#manual-checks)
- [Test data and setup](#test-data-and-setup)
- [Not tested](#not-tested)

## TL;DR

{{How many criteria are covered, by how many automated tests and manual checks, in 1-3 sentences.}}

## Background Context

{{The test tools and folders the repo already has, with the finding IDs that show them.}}

## Coverage

| Acceptance criterion | Checks |
|---|---|
| {{AC-1}} | {{TA-1, TM-1}} |

## Automated tests

| ID | Level | What it checks | File | Covers |
|---|---|---|---|---|
| TA-1 | {{unit, component or end-to-end}} | {{behavior}} | {{path, marked "new" if it does not exist}} | {{AC IDs}} |

## Manual checks

| ID | Steps | Expected result | Covers |
|---|---|---|---|
| TM-1 | {{numbered steps}} | {{result that can be checked}} | {{AC IDs}} |

## Test data and setup

| Need | How to get it |
|---|---|
| {{data, account or setting}} | {{how}} |

## Not tested

| Item | Why |
|---|---|
| {{item, or "None."}} | {{reason}} |
