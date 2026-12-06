---
id: "build-fe-feature"
name: "Build FE Feature"
description: "Workflow for building a front-end feature"
version: 16
status: draft
---

# Build FE Feature

> Purpose: define the workflow for building a front-end feature.
>
> Owner: Trung | Last reviewed: 2026-12-06

## Table of Contents

- [TL;DR](#tldr)
- [Background Context](#background-context)
- [Goal](#goal)
- [Visual overview](#visual-overview)
- [When to use it](#when-to-use-it)
- [Inputs and outputs](#inputs-and-outputs)
- [Phases](#phases)
- [Stages](#stages)
- [Completion criteria](#completion-criteria)

## TL;DR

The workflow takes a front-end feature, described in a Confluence spec, a Figma design or a short idea, and ends when its pull request is merged. Four phases are defined: Define Feature, Plan Implementation, Implement, and Review and Deliver. You push the branch and open the pull request from text the agent writes. The run stays open and handles review comments, in rounds, until you say the pull request is merged.

## Background Context

A feature is one change in an app that users can notice. This [workflow](../../docs/workflow-entities/workflow.md) is how one is built. Each run is recorded as a [workflow execution](../../docs/workflow-entities/workflow-execution.md) in the feature folder.

## Goal

A front-end feature is built as agreed in its approved spec and is ready for review.

## Visual overview

```mermaid
flowchart TD
  IN(["Input: Confluence spec, Figma, short idea or ticket, API docs, notes, app repository"])

  subgraph P1["Phase 1: Define Feature"]
    subgraph S11["01 Collect Inputs"]
      rs["register-sources"] --> sf["set-focus"] --> o11(["feature-sources.md"])
    end
    subgraph S12["02 Analyze and Clarify"]
      ar["analyze-requirement"] --> cg["clarify-gaps"]
      ad["analyze-design<br/>(skipped without a design)"] --> cg
      cg --> o12(["feature-discovery.md"])
    end
    subgraph S13["03 Write Spec"]
      ws["write-spec"] --> cs["check-spec"] --> o13(["feature-spec.md"])
    end
    S11 --> S12 --> S13
  end

  A1{"You approve the spec"}

  subgraph P2["Phase 2: Plan Implementation"]
    subgraph S21["01 Explore Codebase"]
      fr["find-repo"] --> ac["analyze-code"] --> sfit["clarify-spec-fit"] --> o21(["codebase-findings.md"])
    end
    subgraph S22["02 Write Plan"]
      wp["write-plan"] --> cp["check-plan"] --> o22(["implementation-plan.md"])
    end
    subgraph S23["03 Plan Tests"]
      wt["write-test-plan"] --> ct["check-test-plan"] --> o23(["test-plan.md"])
    end
    S21 --> S22 --> S23
  end

  A2{"You approve the plan and the test plan"}

  subgraph P3["Phase 3: Implement"]
    subgraph S31["01 Prepare Workspace"]
      cb["create-feature-branch"] --> rb["record-baseline"] --> o31(["workspace-setup.md"])
    end
    subgraph S32["02 Implement Work Items"]
      iw["implement-work-item<br/>(once for each work item)"] --> wsm["write-summary"] --> csm["check-summary"] --> o32(["implementation-summary.md"])
    end
    S31 --> S32
  end

  A3{"You approve the summary and the branch"}

  subgraph P4["Phase 4: Review and Deliver"]
    subgraph S41["01 Review Code"]
      rc["review-changes"] --> ff["fix-finding<br/>(once for each blocking finding)"] --> o41(["code-review.md"])
    end
    subgraph S42["02 Run Manual Checks"]
      mc["run-manual-check<br/>(once for each manual check)"] --> wr["write-results"] --> cr["check-results"] --> o42(["manual-check-results.md"])
    end
    subgraph S43["03 Prepare Pull Request"]
      fc["run-final-checks"] --> wpr["write-pull-request"] --> cpr["check-pull-request"] --> o43(["pull-request.md"])
    end
    A4{"You approve the pull request text, then open the pull request"}
    subgraph S44["04 Address Review Feedback (rounds)"]
      cc["collect-comments"] --> hc["handle-comment<br/>(once for each comment)"] --> rr["run-round-checks"] --> cf["check-feedback"] --> o44(["review-feedback.md"])
    end
    S41 --> S42 --> S43 --> A4 --> S44
    cf -. "another round" .-> cc
  end

  OUT(["Output: merged pull request, when you say so"])

  IN --> P1 --> A1 --> P2 --> A2 --> P3 --> A3 --> P4 --> OUT

  classDef person stroke-width:3px
  class sf,cg,sfit,fr,rs,cb,rb,mc,cc,hc person
```

How to read it:

- An arrow means "runs after". `clarify-gaps` waits for both analyze tasks.
- A rounded box is an output file. A diamond is a stop where you approve.
- A thick outline is a task that may ask you something: `register-sources` and `find-repo` ask when a source or the repository is missing, `set-focus` asks you to confirm the focus, `run-manual-check` asks you what you saw, `collect-comments` asks for the review comments, and `clarify-gaps` and `clarify-spec-fit` ask questions with proposed answers.
- If the code shows the spec cannot be built as written, phase 2 stops and asks you.
- If the backend has not given an API contract, `clarify-gaps` proposes a draft and asks whether to wait for Backend or build on it. On a draft, the plan puts the API client and its mock data in one work item, and the pull request text says the API is not confirmed.
- If the real contract arrives during the run, add it as a source in `feature-sources.md`. The orchestrator then changes the approved spec as [Approvals and waiting](../../orchestrator.md#approvals-and-waiting) says, and the plan and the client work item follow. After the pull request is merged, the switch to the real contract is a new run.
- A process marked `delegate: true` is run by a sub-agent when the agent can start one: `analyze-requirement`, `analyze-design`, `analyze-code`, `review-changes` and `check-document`. The sub-agent works in its own context and leaves its result in the handoff. The checks and the review are done by an agent that did not write the work.
- `implement-work-item` runs one work item at a time, in plan order. Each item is tested, checked against the starting state and committed locally. Nothing is pushed.
- `fix-finding` and `run-manual-check` also run once for each item. With no blocking findings there are zero items, and the task is complete at once.
- Stage 4 runs in rounds. After each round, you are asked: another round, or is the pull request merged? A dotted arrow means "run again".
- `collect-comments` asks you to paste the review comments. `handle-comment` fixes a comment with a commit, or drafts a reply for you to post. It asks when a comment is unclear or goes against the spec.
- `run-manual-check` asks you to do the check and tell it what you saw. It never marks a check passed on its own.

## When to use it

**Use it when:** you are adding or changing a feature in a front-end app.

**Do not use it when:** you are fixing a bug (use `fix-bug`) or the work is only in the backend.

## Inputs and outputs

Paths are relative to the feature folder, `<feature-folder>`. Each output is saved in the folder of the phase and stage that produce it.

| Type | Item | Description |
|---|---|---|
| Input | Confluence spec (expected) | Links to the spec pages. Usually the main source, and it may cover many features |
| Input | Figma design (expected for UI changes) | A link to the file, or exported images in `assets/` |
| Input | Short idea or ticket (optional) | Names the feature and gives hints on where to look: in chat, `notes.md` or a file in `assets/` |
| Input | API docs (optional) | Links or files in `assets/` |
| Input | Extra context (optional) | Your explanations in `notes.md` or in chat |
| Input | Review comments (from phase 4) | Pasted by you in chat or a file under `assets/`, after you open the pull request |
| Input | App repository (required from phase 2) | The app's repository at `<repo>`, cloned by you. Phase 3 changes it on its own branch |
| Output | `01-define-feature/03-write-spec/feature-spec.md` | The approved feature spec |
| Output | `01-define-feature/02-analyze-and-clarify/questions-to-send.md`, `02-plan-implementation/01-explore-codebase/questions-to-send.md` | Open questions grouped by who answers them, for you to send |
| Output | `02-plan-implementation/01-explore-codebase/codebase-findings.md` | What the code shows about building the feature |
| Output | `02-plan-implementation/02-write-plan/implementation-plan.md` | The approach and the ordered work items |
| Output | `02-plan-implementation/03-plan-tests/test-plan.md` | How each acceptance criterion will be checked |
| Output | `03-implement/01-prepare-workspace/workspace-setup.md` | The branch and the starting state of the repo checks |
| Output | `03-implement/02-implement-work-items/implementation-summary.md` | What was built and how it was checked |
| Output | Branch `feature/<feature-id>` | One local commit for each work item, in `<repo>`. Nothing is pushed |
| Output | `04-deliver/01-review-code/code-review.md` | What the review of the whole branch found |
| Output | `04-deliver/02-run-manual-checks/manual-check-results.md` | The result of each manual check |
| Output | `04-deliver/03-prepare-pull-request/pull-request.md` | The final check results and the pull request title and description |
| Output | `04-deliver/04-address-review-feedback/review-feedback.md` | The review comments and what was done about each |

## Phases

Phases run in order. All four phases are defined. You open the pull request. The agent never pushes.

| Sequence | ID | Name | Description | Phase file |
|---|---|---|---|---|
| 1 | 01-define-feature | Define Feature | Turn the initial inputs into an approved feature spec | [phase.md](01-define-feature/phase.md) |
| 2 | 02-plan-implementation | Plan Implementation | Turn the approved feature spec into a plan, work items and a test plan | [phase.md](02-plan-implementation/phase.md) |
| 3 | 03-implement | Implement | Code the approved work items on a branch, each tested, checked and committed | [phase.md](03-implement/phase.md) |
| 4 | 04-deliver | Review and Deliver | Review the finished branch, do the manual checks and prepare the pull request text | [phase.md](04-deliver/phase.md) |

## Stages

All stages in run order, grouped by phase. The phase file is the source of truth.

| Phase | Sequence | ID | Name | Description | Stage file |
|---|---|---|---|---|---|
| 01-define-feature | 1 | 01-collect-inputs | Collect Inputs | Gather the sources and agree what to read | [stage.md](01-define-feature/01-collect-inputs/stage.md) |
| 01-define-feature | 2 | 02-analyze-and-clarify | Analyze and Clarify | Read the focused sources and resolve gaps | [stage.md](01-define-feature/02-analyze-and-clarify/stage.md) |
| 01-define-feature | 3 | 03-write-spec | Write Spec | Write the feature spec and check it | [stage.md](01-define-feature/03-write-spec/stage.md) |
| 02-plan-implementation | 1 | 01-explore-codebase | Explore Codebase | Read the code and check the spec can be built | [stage.md](02-plan-implementation/01-explore-codebase/stage.md) |
| 02-plan-implementation | 2 | 02-write-plan | Write Plan | Write the implementation plan and check it | [stage.md](02-plan-implementation/02-write-plan/stage.md) |
| 02-plan-implementation | 3 | 03-plan-tests | Plan Tests | Map every acceptance criterion to a check | [stage.md](02-plan-implementation/03-plan-tests/stage.md) |
| 03-implement | 1 | 01-prepare-workspace | Prepare Workspace | Create the branch and record the starting state of the checks | [stage.md](03-implement/01-prepare-workspace/stage.md) |
| 03-implement | 2 | 02-implement-work-items | Implement Work Items | Code each work item, then summarize and check the result | [stage.md](03-implement/02-implement-work-items/stage.md) |
| 04-deliver | 1 | 01-review-code | Review Code | Review the whole branch and fix blocking findings | [stage.md](04-deliver/01-review-code/stage.md) |
| 04-deliver | 2 | 02-run-manual-checks | Run Manual Checks | Guide you through each manual check and fix defects | [stage.md](04-deliver/02-run-manual-checks/stage.md) |
| 04-deliver | 3 | 03-prepare-pull-request | Prepare Pull Request | Run the final checks and write the pull request text | [stage.md](04-deliver/03-prepare-pull-request/stage.md) |
| 04-deliver | 4 | 04-address-review-feedback | Address Review Feedback | Turn review comments into fix commits and draft replies until the pull request is merged | [stage.md](04-deliver/04-address-review-feedback/stage.md) |

## Completion criteria

The workflow is done when:

- [ ] All phases are complete.
- [ ] Every acceptance criterion in `feature-spec.md` passes.
- [ ] `pull-request.md` is approved.
- [ ] Every review comment has an outcome.
- [ ] You said the pull request is merged.
