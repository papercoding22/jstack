---
id: "{{run-id}}"                    # Same as the folder name, e.g. run-001
workflowId: "{{workflow-id}}"
workflowVersion: 1
featureId: "{{feature}}"
featureFolder: "{{path}}"              # Where outputs and run records go
repo: "{{path}}"                       # The code repository; empty until a stage needs it
status: pending                     # pending | running | waiting_for_input | paused | completed | failed | cancelled
currentPhase: "{{phase-id}}"
currentStage: "{{stage-id}}"
startedAt: "{{YYYY-MM-DDTHH:MM±HH:MM}}"
updatedAt: "{{YYYY-MM-DDTHH:MM±HH:MM}}"
finishedAt: ""
---

<!--
How to fill this in:
- Only the orchestrator writes this file.
- Do not copy step progress or results here. They belong in process handoffs.
- Approvals and History are append-only.
- Finishing fills in TL;DR and finishedAt. Never remove the history.
-->

# {{Workflow Name}} Run {{run-id}}

> Purpose: record where this run of the {{workflow-id}} workflow is.
>
> Owner: {{name}} | Last reviewed: {{YYYY-MM-DD}}

## Table of Contents

- [TL;DR](#tldr)
- [Background Context](#background-context)
- [Tasks](#tasks)
- [Waiting on](#waiting-on)
- [Approvals](#approvals)
- [History](#history)

## TL;DR

{{Current status, position and what happens next, in 1-3 sentences.}}

## Background Context

{{Who asked for the run, the request in their words and any existing outputs reused.}}

## Tasks

One row per attempt. A task's status is read from its handoff, not stored here.

| Phase | Stage | Task | Round | Item | Process and version | Attempt | Handoff |
|---|---|---|---|---|---|---|---|
| {{phase-id}} | {{stage-id}} | {{task-id}} | {{round, or "-" if the stage has no rounds}} | {{item-id, or "-" if the task is not repeated}} | {{process-id}} v1 | 1 | [handoff]({{handoffs/task-id.attempt-1.md}}) |

## Waiting on

{{The question or approval needed and from whom, or "Nothing."}}

## Approvals

| Phase | Decision | By | Date | Notes |
|---|---|---|---|---|
| {{phase-id, or "None."}} | {{approved or changes requested}} | {{name}} | {{YYYY-MM-DD}} | {{notes}} |

## History

- {{YYYY-MM-DD HH:MM}} {{status or position change, and why}}
