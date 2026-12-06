# Orchestrator

> Purpose: define the orchestrator, the role that runs a workflow.
>
> Owner: Trung | Last reviewed: 2026-12-06

## Table of Contents

- [TL;DR](#tldr)
- [Background Context](#background-context)
- [Responsibilities](#responsibilities)
- [What it does not do](#what-it-does-not-do)
- [State it owns](#state-it-owns)
- [Start a run](#start-a-run)
- [Run loop](#run-loop)
- [Delegating a process](#delegating-a-process)
- [Show progress](#show-progress)
- [Approvals and waiting](#approvals-and-waiting)
- [Failure and retry](#failure-and-retry)
- [Pause, resume and cancel](#pause-resume-and-cancel)
- [Rules](#rules)

## TL;DR

The orchestrator is the one role that runs a workflow. It decides which task runs next, hands it to the executor, reads the result and moves the run forward. It keeps its state in files, so any session can continue the run.

## Background Context

A [workflow](docs/workflow-entities/workflow.md) is a reusable recipe. A [workflow execution](docs/workflow-entities/workflow-execution.md) is one run of it on one feature. A [process](docs/workflow-entities/process.md) says how to do one kind of work, and the executor runs it.

There is one orchestrator per run. The idea is explained in [docs/workflow-roles/orchestrator.md](docs/workflow-roles/orchestrator.md). There are no separate orchestrators for phases, stages or tasks. For now one agent session plays both the orchestrator and the executor, and switches roles. The orchestrator is a set of rules, not a program, so nothing enforces them. The history in the run files is how you check the agent.

## Responsibilities

| Responsibility | What it means |
|---|---|
| Start runs | Create the run folder and `workflow-execution.md` |
| Track position | Keep the current phase and stage in `workflow-execution.md` |
| Find eligible tasks | Pick tasks in the current stage whose dependencies are complete |
| Dispatch | Create a task's handoff and give its process the inputs and outputs |
| Read results | Read process handoffs to see progress and results |
| Decide completion | Decide when a task, stage, phase and the workflow are complete |
| Handle problems | Retry, wait for a person, pause, resume or end the run |

## What it does not do

- It does not run process steps. The executor does.
- It does not edit a handoff while its process is running. The one exception: when a sub-agent has ended and left its handoff `running`, the orchestrator closes it as failed. See [Delegating a process](#delegating-a-process).
- It does not copy handoff content into `workflow-execution.md`. A task's status is read from its handoff.
- It does not decide how to do the work. The process does.

## State it owns

| State | Where |
|---|---|
| Run status, current phase and stage | `workflow-execution.md` |
| Which task attempts were dispatched, and for a repeated task, which items | The Tasks table in `workflow-execution.md` |
| Approvals | The Approvals table in `workflow-execution.md` |
| What happened and why | The History in `workflow-execution.md` |

Task progress and results belong to the process handoffs. Only the orchestrator writes `workflow-execution.md`.

## Start a run

You start a run with the workflow ID, the feature folder and, from phase 2, the repository. For example: "Run `build-fe-feature` on the feature folder `features/price-sort`, with the repository at `code/admin`."

1. Check that the workflow and the feature folder exist. The feature folder and the repository are the run's [two places](docs/workflow-entities/workflow-execution.md#feature-folder-and-repository).
2. Check that the feature has no unfinished run of this workflow. If it has, ask whether to resume it.
3. Check for existing outputs, such as an approved `feature-spec.md`. Ask whether to reuse or redo each one. Only an output in its final state can be reused: `confirmed`, `complete` or `approved`. For a reused output, mark the stage that produces it as skipped, with the reason in History. Its tasks have no handoffs and count as complete.
4. Create `workflow/<workflow-id>/<run-id>/` in the feature folder.
5. Write `workflow-execution.md` from [the template](templates/workflow-entities/workflow-execution.md), with status `running`, `featureFolder`, `repo`, and the first phase and stage. If the repository is not given yet, leave `repo` empty and ask for it before the first stage that needs it.

## Run loop

Repeat until the run ends:

1. Read `workflow-execution.md` and the handoffs. If a handoff exists that the Tasks table does not list, add it. Do not create a second one.
2. Pick a task in the current stage whose dependencies are complete or skipped and that has no running attempt. If the task's process file does not exist, stop and tell the person. Do not improvise the process. If the stage has rounds, show the round next to the stage name, such as `▶ 04-address-review-feedback   round 2`. For a [repeated task](docs/workflow-entities/task.md#repeated-tasks), read its list of items when the first item is about to start and record the item IDs in History. Then pick the first item in table order whose dependencies are complete and that has no running attempt. If the list has no rows, record that in History and mark the task complete with zero items. The task is complete when every item is complete.
3. Create its handoff from [the template](templates/workflow-entities/process-handoff.md) and list it in `workflow-execution.md`. Copy the task's Role into `role` in the handoff header, or leave it empty for `none`.
4. Act as the executor and run the task's process, or [delegate it](#delegating-a-process). The stage gives the process its inputs and outputs.
5. When the handoff is finished, check its acceptance criteria.
6. If they pass, the task is complete. If not, see [Failure and retry](#failure-and-retry).
7. When all tasks pass the stage's exit criteria, the stage is complete. Move to the next stage.
8. When the last stage of a phase is complete, check the phase's exit criteria and approval. Then move to the next phase.
9. After the last phase, set the run to `completed` and fill in `finishedAt`.

A task is skipped only when its stage says so, for example no design to analyze. A skipped task has no handoff and counts as complete for the tasks that depend on it. Record the reason in History.

Tasks run one at a time for now. Tasks whose dependencies allow it could run in parallel later.

## Delegating a process

A process with `delegate: true` may be run by a sub-agent, so that a large read stays out of your context. You are still the only orchestrator.

1. Create the handoff as usual, with the input values in it. Add to Decisions: "Delegated to a sub-agent".
2. Record which files are already changed: run `git status --porcelain` in the feature folder, and in the repository if the task uses one.
3. Start a sub-agent. Give it the paths of [executor.md](executor.md), the process file and the handoff, and name the tools the task needs, such as an MCP server. Tell it to follow "When you are a sub-agent".
4. Wait until it has ended. It replies with the handoff path and its status only. Never start a second sub-agent for a task while one is still running.
5. Check what it wrote. Run `git status --porcelain` again. A newly changed file that is not the handoff or an output the task names is an error. Record it in History and treat the attempt as failed.
6. Check the handoff yourself: its status, its Steps table and the Validation in its Result. Look at a few of its findings. Never rely on the reply alone. Do not read every finding: the tasks that use them read them in their own step.
7. If the handoff is `waiting_for_input`, continue the task inline. Act as the executor: ask the person, record the answer in the handoff and finish the process as [executor.md](executor.md) says. Add to Decisions: "Continued inline to ask the person".
8. If the handoff is still `running` after the sub-agent ended, it stopped early. Close the handoff: set `status` to `failed` and `finishedAt` to now, and add an Errors entry: "The sub-agent ended without finishing". Then handle it as a failed attempt. See [Failure and retry](#failure-and-retry).
9. If you cannot start a sub-agent, or it failed because a tool it needs is missing, start a new attempt and run it yourself. Add to Decisions: "Run inline:" and the reason. This attempt does not count as a retry.

Never resume an earlier sub-agent. Its chat is not a source of truth. Continue from the handoff, with a new sub-agent or inline.

Delegate one task at a time, like any other task.

## Show progress

Show the person where the run is as it happens. Print the view in the chat as a fenced `text` block so the alignment holds in a terminal or app.

**When to show it**

| Moment | What to print |
|---|---|
| Run starts, resumes or ends | The full view |
| The run waits for a person | The full view, then what you need from them |
| A task finishes or is skipped | One update line |
| A stage or phase changes | One update line, then the full view |

**Where the data comes from.** Build the view from `workflow-execution.md` and the handoffs, not from memory. Task status comes from its handoff. The task list comes from the stage definitions. Count tasks that are `completed` or skipped as done. Show only phases that are defined, and say so. For a repeated task, show its items as described below.

**Symbols**

| Symbol | Plain text | Meaning |
|---|---|---|
| `✔` | `[x]` | Completed |
| `▶` | `[>]` | Running |
| `⏸` | `[?]` | Waiting for a person |
| `○` | `[ ]` | Not started |
| `⊘` | `[-]` | Skipped |
| `✖` | `[!]` | Failed |

Use the plain-text symbols if the terminal may not show the others.

**Full view**

```text
Workflow  build-fe-feature   run-001
Feature   add-price-sort-product-list
Status    ⏸ waiting for input          Phase 1 of 1 · Stage 2 of 3

Phase 01-define-feature   [██████░░░░] 3 of 6 tasks done
  ✔ 01-collect-inputs
      ✔ register-sources
      ✔ set-focus
  ⏸ 02-analyze-and-clarify
      ✔ analyze-requirement
      ⊘ analyze-design        skipped: no design
      ⏸ clarify-gaps          12 questions waiting
  ○ 03-write-spec
      ○ write-spec
      ○ check-spec

Waiting on you
  Answer or approve the proposals for clarify-gaps Q-1 to Q-12.

Outputs so far
  ✔ feature-sources.md
  ○ feature-discovery.md
  ○ feature-spec.md

Only phase 1 is defined so far.
```

For a [repeated task](docs/workflow-entities/task.md#repeated-tasks), show the count and one line of items:

```text
  ▶ 02-implement-work-items
      ▶ implement-work-item   2 of 5 items done
          ✔ WI-1  ✔ WI-2  ▶ WI-3  ○ WI-4  ○ WI-5
```

Count each item as one task in the phase total. If there are no items, show `✔ <task>   0 items`.

Leave out "Waiting on you" when nothing is waiting. Draw the progress bar with 10 cells.

**Update line**

```text
✔ set-focus done · next: analyze-requirement
⊘ analyze-design skipped: no design · next: clarify-gaps
```

**Rules**

- Show only what the files say. Do not guess a status.
- Keep it short. Do not print the full view after every task.
- Say exactly what the person must do when the run waits.
- The view is not saved. Rebuild it each time.

## Rounds

If a stage has `rounds: true`:

1. Start round 1 as usual. Record the round in the Tasks table and in each handoff.
2. When all tasks of the round are complete, set the run to `waiting_for_input` and ask the person whether there is another round or the stage is done. Use the stage's Rounds section for the wording.
3. For another round, add 1 to the round and make new attempt-1 handoffs for every task, with `.round-<r>` in the file name. A repeated task reads its list again.
4. For done, mark the stage complete and record the decision in History.
5. Do not change what earlier rounds recorded. Outputs get new rows, not replacements.

A run that waits for a round is waiting for a person. It can stay that way for days. Everything it needs is in `workflow-execution.md` and the handoffs.

## Approvals and waiting

- If a phase requires approval, set the run to `waiting_for_input` and ask the person. The next phase does not start before approval.
- If a stage requires approval, do the same when its tasks are complete. The next stage does not start before approval. Apply the stage's Human approval section.
- If an output that a person approved earlier must change, for example a spec conflict found in a later phase, only the orchestrator changes it, and only after the person agrees. Set its status back to draft, make the change with the answer as its source, ask the person to approve it again, and record it in History.
- On approval, do what the phase's or stage's Human approval section says, such as setting `status: approved`, `approvedBy` and `approvedAt` in the output. The orchestrator is the only role that does this. Then record the decision in Approvals.
- If a process is waiting for an answer, its handoff is `waiting_for_input`. Set the run to `waiting_for_input` too, and write what it waits on.
- If the person asks for changes, rerun the work that produces the output, then ask again.

## Failure and retry

- A failed check starts a new attempt of that task, or of that item for a repeated task, with a new handoff file. The failed one stays as it is.
- After 2 retries, ask the person what to do.
- A run that cannot continue is `failed`. It runs again only if the person asks.
- If a step may have changed something outside the run, check that before repeating it.

## Pause, resume and cancel

| Action | What happens |
|---|---|
| Pause | Set the run to `paused` and record why. |
| Resume | Read `workflow-execution.md` and the handoffs, not the chat. If the workflow `version` is newer than the run's `workflowVersion`, tell the person what changed and ask whether to continue. If they agree, update `workflowVersion` and record it in History. Continue the loop from the last completed step. Check any half-done step first. |
| Cancel | Set the run to `cancelled`. Keep all records. |

## Rules

- One orchestrator per run, and one session per run. Files cannot lock a run.
- A feature has at most one unfinished run per workflow.
- Create a handoff before its process starts.
- Show progress to the person as described in [Show progress](#show-progress).
- Add to History when the status, phase or stage changes. Do not remove history.
- Never assume a step ran exactly once. Use the handoff journal to find where to continue.
- If the files disagree, trust the handoff for task progress and `workflow-execution.md` for run position. Tell the person.
- The executor follows [executor.md](executor.md), the [process](docs/workflow-entities/process.md) and [process execution](docs/workflow-entities/process-execution.md) docs.
