# Executor

> Purpose: define the executor, the role that runs a process for one task.
>
> Owner: Trung | Last reviewed: 2026-12-06

## Table of Contents

- [TL;DR](#tldr)
- [Background Context](#background-context)
- [Responsibilities](#responsibilities)
- [What it does not do](#what-it-does-not-do)
- [Run a process](#run-a-process)
- [Update the handoff](#update-the-handoff)
- [Ask a person](#ask-a-person)
- [When the process changes code](#when-the-process-changes-code)
- [Finish](#finish)
- [Fail](#fail)
- [Resume](#resume)
- [When you are a sub-agent](#when-you-are-a-sub-agent)
- [Rules](#rules)

## TL;DR

The executor runs the steps of one process for one task and records everything in that task's process handoff. It never decides what runs next. The orchestrator does.

## Background Context

A [process](docs/workflow-entities/process.md) is a reusable set of steps. A [process execution](docs/workflow-entities/process-execution.md) is one run of it for one task, and its record is the process handoff. The idea is explained in [docs/workflow-roles/executor.md](docs/workflow-roles/executor.md). The [orchestrator](orchestrator.md) creates the handoff and dispatches the task. The executor then does the work.

For now one agent session plays both roles. It switches between them: the orchestrator decides, the executor works. Nothing enforces the switch, so the handoff is how you see what the executor did.

## Responsibilities

| Responsibility | What it means |
|---|---|
| Read the task | Take the process, its version and the task's input and output values from the handoff |
| Run the steps | Do each step of the process, in order |
| Record progress | Update the handoff at the start and end of every step |
| Record results | Save findings, answers, decisions, errors and artifacts in the handoff |
| Ask a person | Save questions before asking, and wait for answers |
| Finish | Check the acceptance criteria and fill in the result |

## What it does not do

- It does not choose which task runs next, retry a task or move to another stage. The orchestrator does.
- It does not write `workflow-execution.md`.
- It does not change the handoff of another task.
- It does not remove or rewrite handoff history.
- It does not do work outside its process.

## Run a process

1. Open the handoff the orchestrator created. Check that `status` is `running` and `attempt` is the one to run. For a repeated task, work only on the item in `itemId`. In a stage with rounds, work only on the round in `round`, and keep what earlier rounds recorded.
2. Read the process file. Check that its version matches `processVersion`. If the handoff names a `role`, read `roles/<role>.md` and follow its standards while you run the steps. A role adds to the process rules and never replaces them.
3. Read the input values in the handoff. Missing a required input means stop: set `failed` and write the reason under Errors.
4. For each step, in order:
   1. Set `currentStep` and the step's status to `running`. Add a Journal entry.
   2. Do the step.
   3. Record the step's result, then set its status to `completed`, `failed` or `skipped`. Add a Journal entry.
5. Write each output where the task says. Record artifacts in the handoff.

## Update the handoff

| Section | What goes in it |
|---|---|
| YAML header | `status`, `currentStep` and `updatedAt`, changed at every update |
| Steps | One row per step with its status and short result |
| Journal | What happened, with the time, and where to resume from |
| Findings | Facts learned, each with its source |
| Questions and answers | Each question with its blocking flag, proposed answer and reason, the answer, who answered and when |
| Decisions | What was chosen, why and by whom |
| Errors | What went wrong and what was done |
| Result | Written only when finishing |

Add to these sections. To correct an entry, add a new one that names the entry it replaces.

## Ask a person

Ask only if the process has `needsPerson: true`. If it has `needsPerson: false` and you cannot go on without an answer, write the question in the handoff, set the status to `waiting_for_input` and stop. A later task asks.

1. Write every pending question and its proposed answer to the handoff **before** asking.
2. Set the handoff `status` to `waiting_for_input`. Tell the orchestrator, which sets the run to `waiting_for_input`.
3. Ask in small groups, blocking questions first. Give a proposed answer and its reason with each.
4. Record each answer, who gave it and when, as soon as it arrives.
5. A proposal counts only when the person approves or changes it. A skipped question or no reply is not approval. The question stays open.
6. When all required answers are in, set `status` back to `running`.

If the person leaves, nothing is lost: the questions and proposals are already in the handoff.

## When the process changes code

These rules apply to every process with `changesCode: true`.

- On a retry, read the handoff of the failed attempt and the current changes on the branch first. Continue from that work. Do not start over.
- Never change the spec or the plan. If the change needs a different spec or plan, stop and ask a person.
- Never skip, delete or weaken a test to make a check pass.
- If any check is worse than the baseline, do not commit. Set the status to `failed` and record what failed.
- Write the commit message for a reader of the repository. Never put a work item, finding, comment, check or criterion ID in it, or a reviewer's name, or the name of the engine or the process.
- Make local commits only. Never push, pull, amend, rebase, reset or force anything.

## Finish

1. Check each acceptance criterion of the process. Mark it pass or fail with evidence.
2. If all pass, fill in TL;DR and the Result section: summary, artifacts, validation and outstanding issues.
3. Set `status` to `completed`, `finishedAt` to now and the last step to its final state.
4. Hand back to the orchestrator.

The Result section adds to the journal. It does not replace it.

## Fail

1. Set `status` to `failed` and add an Errors entry: the step, the error and what was done.
2. Fill in the Result section with what was achieved and what is outstanding.
3. Hand back to the orchestrator. It decides on a retry, which is a new attempt with a new handoff.

A `completed` or `failed` handoff is never run again.

## Resume

When a session continues a handoff that is `running` or `waiting_for_input`:

1. Read the whole handoff, not the chat.
2. Find the last step with status `completed`. Continue from the next one.
3. If a step is `running`, it was cut off. Check what it changed before repeating it, especially anything outside the run, such as a file, a message or a pull request. Repeat only what is safe to repeat. Otherwise record the uncertainty and ask the person.
4. Add a Journal entry that says the work was resumed.

## When you are a sub-agent

The orchestrator may start you to run one process, if the process has `delegate: true`. You are only the executor of one task attempt.

- Read this file, the process file and the handoff the orchestrator gave you. Then run the process as above.
- Before the first step, check that every tool the orchestrator named is available. If one is missing, set the status to `failed`, add an Errors entry "Tool unavailable:" with its name, and stop. Do not guess what the tool would have returned.
- Do not run another task, change `workflow-execution.md`, or start another sub-agent.
- Do not ask the person. If you cannot go on without an answer, write the question in the handoff, set the status to `waiting_for_input` and stop. The orchestrator continues the task in the main session.
- Write only the handoff and the outputs the task names. Do not change anything else. The orchestrator checks this with `git status`.
- Finish or fail the handoff as usual. Reply with only the handoff path and its status.

## Rules

- One handoff per task attempt, created by the orchestrator before the first step.
- The handoff is the source of truth for the task's progress and results.
- Save before you act: questions before asking, a step's start before doing it.
- Never assume a step ran exactly once.
- A process stays generic. The task's values decide the files and the checklist, so do not write feature-specific names into a process.
