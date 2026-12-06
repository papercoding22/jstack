---
executionId: "{{run-id}}"           # The workflow execution
workflowId: "{{workflow-id}}"
phaseId: "{{phase-id}}"
stageId: "{{stage-id}}"
taskId: "{{task-id}}"
round: ""                           # Only in a stage with rounds: the round, starting at 1
itemId: ""                          # Only for a repeated task: the item, such as WI-1
processId: "{{process-id}}"
processVersion: 1
role: ""                            # The role from the task row in the stage, or empty for none
attempt: 1                          # A retry gets a new file with the next number
status: running                     # running | waiting_for_input | completed | failed | cancelled
currentStep: "{{step-id}}"
startedAt: "{{YYYY-MM-DDTHH:MM+07:00}}"
updatedAt: "{{YYYY-MM-DDTHH:MM+07:00}}"
finishedAt: ""
---

<!--
How to fill this in:
- This file is both the Process Execution record and its handoff.
- Save it as handoffs/<taskId>.attempt-<n>.md before the process starts. For a repeated task, add .<itemId> after the task ID. In a stage with rounds, add .round-<r> after the task ID, before the item.
- Update it at the start and end of every step.
- Journal, Findings, Questions and answers, Decisions and Errors are append-only.
  To correct an entry, add a new one that names the entry it replaces.
- Finishing fills in TL;DR and Result. Never remove the history.
- Keep every section. Write "None." if it has nothing.
-->

# {{Task Name}} Handoff

> Purpose: record one attempt of the {{task-id}} task.
>
> Owner: {{name}} | Last reviewed: {{YYYY-MM-DD}}

## Table of Contents

- [TL;DR](#tldr)
- [Background Context](#background-context)
- [Inputs and outputs](#inputs-and-outputs)
- [Steps](#steps)
- [Journal](#journal)
- [Findings](#findings)
- [Questions and answers](#questions-and-answers)
- [Decisions](#decisions)
- [Errors](#errors)
- [Result](#result)

## TL;DR

{{Current state and what happens next, in 1-3 sentences. When finished: the key result.}}

## Background Context

{{What this task must achieve. For a retry: why the previous attempt failed.}}

## Inputs and outputs

The values the task gave to the process.

| Type | Name | Value |
|---|---|---|
| Input | {{inputName}} | {{file, earlier result or text}} |
| Output | {{outputName}} | {{file or section of this handoff}} |

## Steps

| Step | Status | Result |
|---|---|---|
| {{step-id}} | {{pending, running, completed, failed or skipped}} | {{short result}} |

## Journal

- {{YYYY-MM-DD HH:MM}} {{step-id}}: {{what happened, and where to resume from}}

## Findings

| ID | Finding | Source |
|---|---|---|
| F-1 | {{one fact learned}} | {{source and part}} |

## Questions and answers

| ID | Question | Blocking | Proposed answer and reason | Answer | Answered by and date |
|---|---|---|---|---|---|
| Q-1 | {{question}} | {{yes or no}} | {{proposal and why}} | {{answer or "open"}} | {{name, YYYY-MM-DD}} |

## Decisions

| Decision | Reason | Decided by |
|---|---|---|
| {{decision}} | {{reason}} | {{name or agent}} |

## Errors

| Time | Step | Error | What was done |
|---|---|---|---|
| {{time}} | {{step-id}} | {{error}} | {{retry, ask or stop}} |

## Result

**Summary:** {{what was achieved}}

**Artifacts:** {{files and links created or changed}}

**Validation:**

- [ ] {{acceptance criterion of the process: pass or fail, with evidence}}

**Outstanding issues:** {{open items}}
