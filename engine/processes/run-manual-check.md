---
id: "run-manual-check"
name: "Run Manual Check"
description: "Guide a person through one manual check, record the result and fix a defect if it fails"
version: 1
status: draft
needsPerson: true
delegate: false
---

# Run Manual Check

> Purpose: define how to guide a person through one manual check, record what happens and fix a defect it shows.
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

Give the person the steps and the expected result one at a time, record pass or fail, and on a failure record the defect, fix it, and ask the person to repeat the check.

## Background Context

Some behavior can only be judged by a person looking at the running app: layout, keyboard use, wording. The agent cannot see the screen, so the person is the one who checks. The agent keeps the procedure exact, writes down what was seen, and fixes what was found. The fix follows the same rules as any other change on the branch.

## Inputs and outputs

The task gives a value for each name.

| Type | Name | Required | Description |
|---|---|---|---|
| Input | check | yes | The manual check: its steps, expected result and the criteria it covers |
| Input | setup | yes | The data, account or setting the check needs |
| Input | repo | yes | The repository and the branch, used only if a fix is needed |
| Input | commands | yes | The checks to run after a fix |
| Input | baseline | yes | The starting results of those checks |
| Input | commitStyle | yes | How to write a commit message |
| Output | result | yes | Pass or fail, what was seen, and the defect if there was one |
| Output | changes | when a fix was made | The files changed and the commit |

## Steps

Record the start and result of each step in the process handoff.

| ID | Step | Result |
|---|---|---|
| prepare | Tell the person how to start the app and set up the data from `setup`. Wait until the person says it is ready | Ready |
| guide | Give the steps of `check` and the expected result. Ask the person: pass or fail, and what was seen. Wait | Observation |
| record | Record the answer in the handoff, in the person's words | `result` |
| fix | If it failed, record the defect, then fix it with the smallest change. Add a test if one can catch it. Run `commands` and compare with `baseline` | Fix checked |
| commit | If the checks are no worse than the baseline, make one commit that follows `commitStyle` | `changes` |
| repeat | After a fix, ask the person to repeat the check from the start. Record the new answer in `result` | Final `result` |

## Rules

- Give one step at a time if the check is long. Do not guess what the person saw.
- Never mark a check passed on your own. Only the person's answer counts.
- A check is repeated in full after a fix, not only the failing step.
- If the check still fails after the fix, set the status to `failed` and record the defect again. The orchestrator starts a new attempt, up to 2 retries.
- If the fix needs a change to the spec or the plan, stop and ask the person.
- A check worse than the baseline after a fix is a failed attempt. Do not commit.
- Commit messages never contain check, work item or criteria IDs, or the name of this tool or the process. Never push, amend or rebase.
- If the person leaves, set the status to `waiting_for_input` and keep the question in the handoff.

Example: "Press Tab until the price header is focused, then press Enter. Expected: the list sorts lowest price first. Did that happen?"

## Acceptance criteria

- [ ] The person answered pass or fail, and the answer is recorded.
- [ ] A failure has a recorded defect.
- [ ] A fix, if made, has one commit and is no worse than the baseline.
- [ ] The check was repeated in full after a fix.
- [ ] Nothing was pushed.
