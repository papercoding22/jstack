# Engine

## Overview

The engine is a set of Markdown files that an AI agent follows to carry out a piece of work step by step. Nothing runs by itself. The agent reads the files, does the work and records what it did in files, so any later session can continue.

A workflow is split into smaller parts:

```text
Workflow → Phase → Stage → Task → Process → Steps
```

| Part | What it is |
|---|---|
| [Workflow](docs/workflow-entities/workflow.md) | The whole recipe, such as `build-fe-feature` |
| [Phase](docs/workflow-entities/phase.md) | A major part that ends with a result a person can approve |
| [Stage](docs/workflow-entities/stage.md) | A group of related tasks inside a phase |
| [Task](docs/workflow-entities/task.md) | One piece of work. Each task is carried out by exactly one process |
| [Process](docs/workflow-entities/process.md) | A reusable way to do one kind of work, as a list of steps |

Two roles run a workflow. The [orchestrator](orchestrator.md) decides what runs next and keeps the state of the run. The [executor](executor.md) runs one process and records its progress in a process handoff. For now one agent session plays both roles.

Files in `engine/` are definitions: what should happen. A run is one use of a definition on one feature. Its records are saved in the feature folder, so the same workflow can run many times. See [workflow execution](docs/workflow-entities/workflow-execution.md).

## Folder structure

```text
engine/
├── AGENTS.md                                    # Main instructions for AI agents in engine/
├── ARCHITECTURE.md                              # How the engine is built and why
├── CLAUDE.md                                    # Imports AGENTS.md
├── README.md                                    # This file: the folder structure
├── executor.md                                  # The role that runs a process for one task
├── orchestrator.md                              # The role that runs a workflow
├── docs/                                        # Explanations of engine concepts
│   ├── workflow-entities/                       # The parts that make up a workflow
│   │   ├── phase.md                             # What a phase is
│   │   ├── process.md                           # What a process is
│   │   ├── process-execution.md                 # What a process execution is
│   │   ├── stage.md                             # What a stage is
│   │   ├── task.md                              # What a task is
│   │   ├── workflow.md                          # What a workflow is
│   │   └── workflow-execution.md                # What a workflow execution is, and how one is started and managed
│   └── workflow-roles/                          # The roles that run a workflow
│       ├── executor.md                          # What the executor is
│       └── orchestrator.md                      # What the orchestrator is
├── processes/                                   # Reusable process definitions
│   ├── analyze-code.md                          # Read the relevant code and record what it shows
│   ├── analyze-design.md                        # Read design sources and record screens, states and components
│   ├── analyze-requirement.md                   # Read written sources and record what they say
│   ├── check-document.md                        # Check a document against criteria and fix gaps
│   ├── clarify-gaps.md                          # Resolve missing information by asking a person
│   ├── collect-comments.md                      # Take a batch of comments from a person and record one row each
│   ├── create-branch.md                         # Create a local branch for a piece of work
│   ├── find-repo.md                             # Check a repository is available and record its state
│   ├── fix-finding.md                           # Fix one review finding, check it and commit it
│   ├── handle-comment.md                        # Fix one review comment with a commit, or draft a reply
│   ├── implement-work-item.md                   # Make one planned change, test it, check it and commit it
│   ├── register-sources.md                      # List the sources and check that each can be opened
│   ├── review-changes.md                        # Review the whole branch and record findings
│   ├── run-checks.md                            # Run a repository's checks and compare with a baseline
│   ├── run-manual-check.md                      # Guide a person through one manual check and fix defects
│   ├── set-focus.md                             # Agree which parts of the sources to read
│   └── write-document.md                        # Write a document from a template using sourced information
├── roles/                                       # Role profiles a task can run as, named in the stage's Role column
│   ├── senior-frontend.md                       # Builds UI changes that match the repo, the design and the spec
│   ├── senior-qa.md                             # Plans and runs checks that prove the feature works
│   └── tech-lead.md                             # Plans work items, order, risks and tests
├── templates/                                   # Blank files to copy when creating definitions, records and outputs
│   ├── document.md                              # The skeleton every document starts with
│   ├── workflow-outputs/                        # Documents a workflow produces about a feature
│   │   ├── code-review.md                       # What the review of the whole branch found
│   │   ├── codebase-findings.md                 # What the code shows about building the feature
│   │   ├── feature-discovery.md                 # What was learned from the sources
│   │   ├── feature-sources.md                   # What to read and what to skip
│   │   ├── feature-spec.md                      # What the feature must do
│   │   ├── foundation-spec.md                   # The tokens, components and usages a UI foundation covers
│   │   ├── implementation-plan.md               # How the feature will be built
│   │   ├── implementation-summary.md            # What was built and how it was checked
│   │   ├── manual-check-results.md              # The result of each manual check
│   │   ├── pull-request.md                      # Review and check results, and the pull request text
│   │   ├── questions-to-send.md                 # Open questions grouped by who answers them, ready to send
│   │   ├── review-feedback.md                   # The review comments and what was done about each
│   │   ├── test-plan.md                         # How each acceptance criterion will be checked
│   │   └── workspace-setup.md                   # The branch and the starting state of the checks
│   └── workflow-entities/                       # Definitions and run records
│       ├── clarification-report.md              # Default report of clarify-gaps
│       ├── phase.md                             # Phase definition
│       ├── process.md                           # Process definition
│       ├── process-handoff.md                   # Record of one process execution
│       ├── stage.md                             # Stage definition
│       ├── workflow.md                          # Workflow definition
│       └── workflow-execution.md                # Record of one workflow run
└── workflows/                                   # Workflow definitions
    ├── workflows.md                             # Table of all workflows, one row each
    ├── build-fe-feature/                        # Workflow for building a front-end feature
    │   ├── workflow.md                          # Workflow definition, with its phases and stages
    │   ├── 01-define-feature/                   # Phase 1: define the feature
    │   │   ├── phase.md                         # Phase definition
    │   │   ├── 01-collect-inputs/stage.md       # Stage 1
    │   │   ├── 02-analyze-and-clarify/stage.md  # Stage 2
    │   │   └── 03-write-spec/stage.md           # Stage 3
    │   ├── 02-plan-implementation/              # Phase 2: plan the implementation
    │   │   ├── phase.md                         # Phase definition
    │   │   ├── 01-explore-codebase/stage.md     # Stage 1
    │   │   ├── 02-write-plan/stage.md           # Stage 2
    │   │   └── 03-plan-tests/stage.md           # Stage 3
    │   ├── 03-implement/                        # Phase 3: implement the plan
    │   │   ├── phase.md                         # Phase definition
    │   │   ├── 01-prepare-workspace/stage.md    # Stage 1
    │   │   └── 02-implement-work-items/stage.md # Stage 2
    │   └── 04-deliver/                          # Phase 4: review and deliver
    │       ├── phase.md                         # Phase definition
    │       ├── 01-review-code/stage.md          # Stage 1
    │       ├── 02-run-manual-checks/stage.md    # Stage 2
    │       ├── 03-prepare-pull-request/stage.md # Stage 3
    │       └── 04-address-review-feedback/stage.md # Stage 4
    ├── build-ui-foundation/                     # Workflow for building shared UI components, layouts and design tokens
    │   ├── workflow.md                          # Workflow definition, with its phases and stages
    │   ├── 01-define-foundation/                # Phase 1: define the foundation, reading the design and the code
    │   │   ├── phase.md                         # Phase definition
    │   │   ├── 01-collect-inputs/stage.md       # Stage 1
    │   │   ├── 02-analyze-and-clarify/stage.md  # Stage 2
    │   │   └── 03-write-spec/stage.md           # Stage 3
    │   ├── 02-plan-implementation/              # Phase 2: plan the implementation
    │   │   ├── phase.md                         # Phase definition
    │   │   ├── 01-write-plan/stage.md           # Stage 1
    │   │   └── 02-plan-tests/stage.md           # Stage 2
    │   ├── 03-implement/                        # Phase 3: implement the plan
    │   │   ├── phase.md                         # Phase definition
    │   │   ├── 01-prepare-workspace/stage.md    # Stage 1
    │   │   └── 02-implement-work-items/stage.md # Stage 2
    │   └── 04-deliver/                          # Phase 4: review and deliver
    │       ├── phase.md                         # Phase definition
    │       ├── 01-review-code/stage.md          # Stage 1
    │       ├── 02-run-manual-checks/stage.md    # Stage 2
    │       ├── 03-prepare-pull-request/stage.md # Stage 3
    │       └── 04-address-review-feedback/stage.md # Stage 4
    └── fix-bug/                                 # Workflow for fixing a bug (empty)
```

Run records are not stored here. A run is saved in its feature folder: `<feature-folder>/workflow/<workflow-id>/<run-id>/`.

Update this file when you add, move, rename or remove a file or folder in `engine/`.

## How to use the engine

The engine is files. An AI agent follows them: one session plays the [orchestrator](orchestrator.md) and the [executor](executor.md). You talk to the agent in plain language.

### Before you start

1. Create a feature folder, and clone the app's repository: from phase 2 for `build-fe-feature`, from phase 1 for `build-ui-foundation`. The engine calls them `<feature-folder>` and `<repo>`, and you give their paths when you start a run. See [feature folder and repository](docs/workflow-entities/workflow-execution.md#feature-folder-and-repository).
2. Give the agent the idea. Write it in `notes.md`, put files in `assets/` (designs, PDFs, exports), or say it in chat.
3. Pick a workflow from [workflows.md](workflows/workflows.md). Use `build-fe-feature` for a feature users notice, and `build-ui-foundation` for shared components, layouts and design tokens that many features use. In `build-fe-feature`, all four phases are defined: Define Feature, Plan Implementation, Implement, and Review and Deliver. Implement and Review and Deliver change the repository on its own branch, with local commits only. The engine never pushes. You push the branch and open the pull request from text the agent writes, then bring the review comments. The run stays open, in rounds, until you say the pull request is merged.

### Run a workflow

Tell the agent which workflow and which feature:

> Run `build-fe-feature` on the feature folder `features/price-sort`, with the repository at `code/admin`.

The agent checks the feature exists, asks whether to reuse outputs it finds, creates `workflow/<workflow-id>/<run-id>/` in the feature folder and starts. See [how a run starts](docs/workflow-entities/workflow-execution.md#how-a-workflow-is-started-and-managed).

### During a run

- **Answer questions.** Each question comes with a proposed answer and a reason. A proposal counts only after you approve or change it. A skip is not approval.
- **Approve phases.** If a phase requires approval, the run waits for you before the next phase.
- **Watch progress.** The agent prints the workflow's progress in the chat: phases, stages and tasks with their status, and what it needs from you. See [Show progress](orchestrator.md#show-progress).
- **Check the work.** Outputs appear in `<phase-id>/<stage-id>/` of the feature folder, for example `01-define-feature/03-write-spec/feature-spec.md`.

### Pause, resume and cancel

| You want to | Say |
|---|---|
| Stop for now | "Pause run `run-001`" |
| Continue later, in any session | "Resume run `run-001` on this feature" |
| End the run | "Cancel run `run-001`" |

A resumed session reads the run files, not the chat, so nothing depends on an old conversation.

### See where a run is

| File | Shows |
|---|---|
| `workflow-execution.md` | Status, current phase and stage, approvals and history |
| `handoffs/<taskId>.attempt-<n>.md` | What one task did: steps, findings, questions, decisions and result |
| `handoffs/<taskId>.<itemId>.attempt-<n>.md` | The same, for one item of a repeated task. A stage with rounds adds `.round-<r>` after the task ID |

### Limits

- Use one session per run. Files cannot lock a run.
- Nothing enforces the rules. The history in the run files is how you check the agent.
- A task can run only if its process file exists. Today these processes are written: [find-repo](processes/find-repo.md), [analyze-code](processes/analyze-code.md), [register-sources](processes/register-sources.md), [set-focus](processes/set-focus.md), [analyze-requirement](processes/analyze-requirement.md), [analyze-design](processes/analyze-design.md), [clarify-gaps](processes/clarify-gaps.md), [write-document](processes/write-document.md), [check-document](processes/check-document.md), [create-branch](processes/create-branch.md), [run-checks](processes/run-checks.md), [implement-work-item](processes/implement-work-item.md), [review-changes](processes/review-changes.md), [fix-finding](processes/fix-finding.md), [run-manual-check](processes/run-manual-check.md), [collect-comments](processes/collect-comments.md) and [handle-comment](processes/handle-comment.md).

### Extend the engine

1. Copy the template from `templates/` and fill it in. Do not write a new kind of file without a template.
2. Add the new file to the right folder.
3. Update the folder structure above.
