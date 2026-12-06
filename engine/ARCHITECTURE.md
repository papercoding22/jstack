# Engine Architecture

> Purpose: explain how the AI Agent Workflow Engine is built, who owns which state, and why.
>
> Owner: Trung | Last reviewed: 2026-12-06

## Table of Contents

- [TL;DR](#tldr)
- [Background Context](#background-context)
- [High-level Architecture Overview](#high-level-architecture-overview)
- [The model](#the-model)
- [How a run works](#how-a-run-works)
- [State and sources of truth](#state-and-sources-of-truth)
- [Mechanisms](#mechanisms)
- [Failure and recovery](#failure-and-recovery)
- [Current workflows](#current-workflows)
- [Limits and open items](#limits-and-open-items)
- [Where to read more](#where-to-read-more)

## TL;DR

The engine is a set of Markdown and YAML files that an AI agent follows. Definitions say what should happen. A run records what did happen, in files, so it survives restarts. One orchestrator role decides what runs next. An executor role runs one process for one task. The process handoff is the only record of a task's work.

## Background Context

The engine has no server or program. An AI agent, such as Claude Code or Codex, reads the files and plays the roles. This keeps the MVP small and easy to change, but it means the files must be exact, because the agent follows them literally. Everything that matters is saved in files. Nothing critical lives in the chat.

## High-level Architecture Overview

The engine has four parts. A person works with an AI agent. The agent follows definitions, and saves what it does in run records and outputs.

```mermaid
flowchart TB
  P["You<br/>start a run, answer questions, approve"]
  S["Sources<br/>ticket, Figma, API docs, notes"]
  A["Agent session<br/>orchestrator and executor roles<br/>sub-agents for some processes"]
  D["Definitions: engine/<br/>workflows, phases, stages, processes, templates"]
  R["Run records: feature-folder/workflow/<br/>workflow-execution.md and handoffs"]
  O["Outputs<br/>feature documents and commits in the repo"]

  P <-->|"questions and approvals"| A
  S -->|"read"| A
  A -->|"follows"| D
  A -->|"writes progress"| R
  A -->|"produces"| O
  R -->|"resumes from"| A
```

| Part | What it is | Where it lives | Changes during a run? |
|---|---|---|---|
| Definitions | What should happen: the steps, the order, the documents to produce | `engine/` | No |
| Agent session | The roles that carry out the definitions: one orchestrator, one executor, and optional sub-agents | A Claude Code or Codex session | Yes, but nothing important is kept only here |
| Run records | What did happen: status, task attempts, approvals, history and each task's handoff | `<feature-folder>/workflow/<workflow-id>/<run-id>/` | Yes |
| Outputs | The results: feature documents and the code | The feature folder and `<repo>` | Yes |

Five rules shape everything else:

- **One orchestrator.** It decides what runs next. There are no phase, stage or task orchestrators.
- **One handoff.** The process handoff is the only record of a task's work. Higher levels are read from it.
- **Definitions apart from runs.** One definition can have many runs, and a run never changes it.
- **Files, not chat.** Everything needed to resume is saved, so a run survives a closed session or a restart.
- **People decide.** Approvals, unclear answers and anything pushed or posted stay with a person.

## The model

A [workflow](docs/workflow-entities/workflow.md) is built from parts that nest. The cardinality is fixed:

| Level | Contains | Rule |
|---|---|---|
| Workflow | one or more Phases | One definition can have many runs |
| Phase | one or more Stages | Runs in order. May require a person's approval |
| Stage | one or more Tasks | May require approval, and may run in rounds |
| Task | exactly one Process | One row in the stage. It never coordinates several processes |
| Process | one or more Steps | Reusable. Says how, not on what |
| Step | one action | Recorded in the handoff |

Two ideas keep the parts reusable:

- **A process is generic and a task gives it values.** The stage's "Process inputs and outputs" section says which files and answers the process works on. The same process can serve many tasks.
- **A task can repeat.** It runs once for each item of a list, such as a work item or a review comment, with its own handoff for each.

## How a run works

```mermaid
flowchart LR
  subgraph DEF["Definitions: engine/"]
    W["Workflow, Phase, Stage files"]
    PR["Processes"]
    TP["Templates"]
  end

  subgraph SESSION["Agent session"]
    OR["Orchestrator role<br/>orchestrator.md"]
    EX["Executor role<br/>executor.md"]
  end

  SUB["Sub-agent<br/>executor only"]

  subgraph RUN["Run records: feature-folder/workflow/id/run-id/"]
    WE["workflow-execution.md"]
    HO["handoffs/*.md"]
  end

  OUT["Outputs in the feature folder<br/>and commits in the repo"]

  W --> OR
  PR --> EX
  TP --> EX
  OR -->|"creates handoff, dispatches"| EX
  OR -.->|"delegates"| SUB
  EX -->|"records progress"| HO
  SUB -->|"records progress"| HO
  EX --> OUT
  SUB --> OUT
  HO -->|"read and checked"| OR
  OR -->|"writes status, history, approvals"| WE
```

The orchestrator repeats this loop until the run ends:

1. Read `workflow-execution.md` and the handoffs. Never rely on the chat.
2. Pick a task whose dependencies are complete or skipped and that has no running attempt.
3. Create its handoff and list it in `workflow-execution.md`.
4. Run the task's process as the executor, or delegate it to a sub-agent.
5. Check the finished handoff against the process's acceptance criteria.
6. Pass: the task is complete. Fail: retry as a new attempt.
7. When a stage, then a phase, meets its exit criteria, move on. Stop for approval where a phase or stage requires it.

## State and sources of truth

Each piece of state has one owner and one place.

| State | Lives in | Written by |
|---|---|---|
| What should happen | Definition files in `engine/` | People, between runs |
| Run status, current phase and stage, task attempts, approvals, history | `workflow-execution.md` | Orchestrator only |
| A task's progress, step results, findings, questions, decisions, errors, final result | The process handoff, `handoffs/<taskId>...attempt-<n>.md` | Executor, or its sub-agent |
| The feature's documents | The feature folder, one file for each output | The process that produces it |
| The code | `<repo>`, on the feature branch Processes with `changesCode: true`: `implement-work-item`, `fix-finding`, `run-manual-check`, `handle-comment` |

The process handoff is the only handoff object. There are no task, stage, phase or workflow handoffs. The orchestrator reads and aggregates process handoffs to know progress at every higher level. A handoff is an append-only journal: finishing it adds a summary and result, and never replaces the history.

## Mechanisms

| Mechanism | What it is | Where it is defined |
|---|---|---|
| Definition and run | Definitions are never changed by a run. A run records which workflow version it started with. On resume, a newer version is raised with the person | [workflow-execution.md](docs/workflow-entities/workflow-execution.md) |
| Human approval | A phase or a stage can stop for a person. Only the orchestrator records the approval and changes an approved output | [phase.md](docs/workflow-entities/phase.md), [stage.md](docs/workflow-entities/stage.md) |
| Repeated tasks | One task runs once for each row of a table, such as a plan's work items. Items run one at a time, in table order | [task.md](docs/workflow-entities/task.md) |
| Rounds | A stage can run its tasks again as a new round, such as for review comments. Earlier rounds are never changed | [stage.md](docs/workflow-entities/stage.md) |
| Delegation | A process with `delegate: true` may run in a sub-agent that plays only the executor. The handoff stays the source of truth | [process.md](docs/workflow-entities/process.md) |
| Roles | A task can name a role, such as `tech-lead`. The executor reads the role's standards with the process. | [roles/](roles/), [task.md](docs/workflow-entities/task.md) |
| Questions to people | A process that needs an answer sets its handoff to `waiting_for_input`. The run waits, and nothing depends on the chat staying open | [executor.md](executor.md) |
| Templates | Every output document is made from a template with a fixed shape | [templates/](templates/) |

## Failure and recovery

- **Durable by design.** A run depends on no chat, session or process staying alive. To resume, the orchestrator rereads the run record and the handoffs and continues from a safe point.
- **Retries are new attempts.** A failed task gets a new handoff file. The failed one stays as evidence. After 2 retries, the orchestrator asks the person.
- **No duplicate dispatch.** The orchestrator starts a task only if it has no running attempt. If a handoff exists that the run record does not list, it adds that handoff. It never creates a second one.
- **Side effects are checked, not assumed.** A step may have run once, twice or partly. Before repeating a step that may have changed something outside the run, such as a commit, the process checks the current state. A retry of a code change continues from what is already on the branch.
- **No pushing.** The engine never pushes, and never posts for a person. This keeps the riskiest side effects with the person.

## Current workflows

| Workflow | Status | What it does |
|---|---|---|
| `build-fe-feature` | draft | Builds a front-end feature in four phases: Define Feature, Plan Implementation, Implement, and Review and Deliver. It ends when you say the pull request is merged |
| `build-ui-foundation` | draft | Builds shared UI components, layouts and design tokens in the same four phases, reading the code in phase 1 and moving existing usages to the new pieces |
| `fix-bug` | empty | Not defined yet |

## Limits and open items

- Tasks run one at a time. Tasks whose dependencies allow it could run in parallel later.
- A task can depend only on tasks in its own stage.
- The files are followed by an agent, not enforced by a program. A mistake in a definition shows up at run time. The checks listed in [AGENTS.md](AGENTS.md) catch most of them.
- Phases 2 to 4 of `build-fe-feature` have not been run on real code. Delegation and rounds are the least tested parts.
- Not every agent can start sub-agents, so a delegable process must also work when run in the main session.

## Where to read more

- [README.md](README.md): the folder structure and how to use the engine.
- [orchestrator.md](orchestrator.md) and [executor.md](executor.md): the rules each role follows.
- [docs/](docs/): one explanation for each concept.
- [AGENTS.md](AGENTS.md): rules for agents that run or change the engine.
