---
id: "build-ui-foundation"
name: "Build UI Foundation"
description: "Workflow for building shared UI components, layouts and design tokens"
version: 1
status: draft
---

# Build UI Foundation

> Purpose: define the workflow for building shared UI components, layouts and design tokens that many features use.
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

The workflow takes shared UI pieces from a Figma design system, such as design tokens, a button or a page layout, and builds them in the app's repository. It also moves existing code to them where you choose. Four phases are defined: Define Foundation, Plan Implementation, Implement, and Review and Deliver. It ends when you say the pull request is merged.

## Background Context

A foundation is a piece many features build on and no user notices alone: a design token, a component or a layout. [build-fe-feature](../build-fe-feature/workflow.md) is shaped around screens and user flows, which do not fit a component with variants or a set of tokens. This [workflow](../../docs/workflow-entities/workflow.md) differs from it in three ways. The code is read in phase 1, because a foundation is defined by what it adds to or replaces in the repository. The spec lists tokens, components with their props and states, and existing usages to migrate, not screens and business rules. The checks compare every variant and state with Figma. Phases 3 and 4 work as in `build-fe-feature`. Each run is recorded as a [workflow execution](../../docs/workflow-entities/workflow-execution.md) in the feature folder.

## Goal

The shared UI pieces are built as agreed in their approved spec, the chosen usages use them, and the branch is ready for review.

## Visual overview

```mermaid
flowchart TD
  IN(["Input: Figma design system, short idea or ticket, design system docs, notes, app repository"])

  subgraph P1["Phase 1: Define Foundation"]
    subgraph S11["01 Collect Inputs"]
      rs["register-sources"] --> sf["set-focus"] --> o11(["feature-sources.md"])
    end
    subgraph S12["02 Analyze and Clarify"]
      ar["analyze-requirement"] --> cg["clarify-gaps"]
      fr["find-repo"] --> ac["analyze-code"] --> cg
      ad["analyze-design<br/>(skipped without a design)"] --> cg
      cg --> o12(["codebase-findings.md<br/>foundation-discovery.md"])
    end
    subgraph S13["03 Write Spec"]
      ws["write-spec"] --> cs["check-spec"] --> o13(["foundation-spec.md"])
    end
    S11 --> S12 --> S13
  end

  A1{"You approve the spec"}

  subgraph P2["Phase 2: Plan Implementation"]
    subgraph S21["01 Write Plan"]
      wp["write-plan"] --> cp["check-plan"] --> o21(["implementation-plan.md"])
    end
    subgraph S22["02 Plan Tests"]
      wt["write-test-plan"] --> ct["check-test-plan"] --> o22(["test-plan.md"])
    end
    S21 --> S22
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
  class sf,cg,fr,rs,cb,rb,mc,cc,hc person
```

How to read it:

- An arrow means "runs after". `clarify-gaps` waits for `analyze-requirement`, `analyze-design` and `analyze-code`.
- A rounded box is an output file. A diamond is a stop where you approve.
- A thick outline is a task that may ask you something: `register-sources` and `find-repo` ask when a source or the repository is missing, `set-focus` asks you to confirm the focus, `clarify-gaps` asks questions with proposed answers, `run-manual-check` asks you what you saw, and `collect-comments` asks for the review comments.
- The repository is needed from phase 1 and only read until phase 3.
- When the design and the code disagree, such as a color value or a prop name, `clarify-gaps` asks. It never picks one silently.
- The plan orders work as tokens, then components and layouts, then migrations of existing usages. An old component is deleted only when no usage is left.
- Components use tokens, never raw values, and hold no feature logic: no API calls and no business rules.
- A process marked `delegate: true` is run by a sub-agent when the agent can start one: `analyze-requirement`, `analyze-design`, `analyze-code`, `review-changes` and `check-document`. The sub-agent works in its own context and leaves its result in the handoff. The checks and the review are done by an agent that did not write the work.
- `implement-work-item` runs one work item at a time, in plan order. Each item is tested, checked against the starting state and committed locally. Nothing is pushed.
- `fix-finding` and `run-manual-check` also run once for each item. With no blocking findings there are zero items, and the task is complete at once.
- Stage 4 runs in rounds. After each round, you are asked: another round, or is the pull request merged? A dotted arrow means "run again".
- `run-manual-check` asks you to compare the component with its Figma snapshot and tell it what you saw. It never marks a check passed on its own.

## When to use it

**Use it when:** you are adding or changing design tokens, a shared component or a layout that several features use, and moving existing code to it.

**Do not use it when:** the piece is used by one feature only (build it in that feature with `build-fe-feature`), you are fixing a bug (use `fix-bug`), or the work is app setup, navigation, a shared non-UI library, an API or infrastructure.

## Inputs and outputs

Paths are relative to the feature folder, `<feature-folder>`. Each output is saved in the folder of the phase and stage that produce it.

| Type | Item | Description |
|---|---|---|
| Input | Figma design system (expected) | A link to the library file or the pages with the components and variables |
| Input | Short idea or ticket (expected) | Names the components and tokens, and the features that need them: in chat, `notes.md` or a file in `assets/` |
| Input | Design system docs (optional) | Confluence pages or files in `assets/` with usage rules |
| Input | Extra context (optional) | Your explanations in `notes.md` or in chat |
| Input | Review comments (from phase 4) | Pasted by you in chat or a file under `assets/`, after you open the pull request |
| Input | App repository (required from phase 1) | The app's repository at `<repo>`, cloned by you. Read only until phase 3, which changes it on its own branch |
| Output | `01-define-foundation/01-collect-inputs/feature-sources.md` | The agreed focus |
| Output | `01-define-foundation/02-analyze-and-clarify/codebase-findings.md` | What the repository has today: components, tokens and usages |
| Output | `01-define-foundation/02-analyze-and-clarify/foundation-discovery.md` | Findings, gaps and answers |
| Output | `01-define-foundation/02-analyze-and-clarify/questions-to-send.md` | Open questions grouped by who answers them, for you to send |
| Output | `01-define-foundation/03-write-spec/foundation-spec.md` | The approved foundation spec |
| Output | `02-plan-implementation/01-write-plan/implementation-plan.md` | The approach and the ordered work items |
| Output | `02-plan-implementation/02-plan-tests/test-plan.md` | How each acceptance criterion will be checked |
| Output | `03-implement/01-prepare-workspace/workspace-setup.md` | The branch and the starting state of the repo checks |
| Output | `03-implement/02-implement-work-items/implementation-summary.md` | What was built and how it was checked |
| Output | Branch `foundation/<feature-id>` | One local commit for each work item, in `<repo>`. Nothing is pushed |
| Output | `04-deliver/01-review-code/code-review.md` | What the review of the whole branch found |
| Output | `04-deliver/02-run-manual-checks/manual-check-results.md` | The result of each manual check |
| Output | `04-deliver/03-prepare-pull-request/pull-request.md` | The final check results and the pull request title and description |
| Output | `04-deliver/04-address-review-feedback/review-feedback.md` | The review comments and what was done about each |

## Phases

Phases run in order. All four phases are defined. You open the pull request. The agent never pushes.

| Sequence | ID | Name | Description | Phase file |
|---|---|---|---|---|
| 1 | 01-define-foundation | Define Foundation | Turn the design system sources and the current code into an approved foundation spec | [phase.md](01-define-foundation/phase.md) |
| 2 | 02-plan-implementation | Plan Implementation | Turn the approved foundation spec into a plan, work items and a test plan | [phase.md](02-plan-implementation/phase.md) |
| 3 | 03-implement | Implement | Code the approved work items on a branch, each tested, checked and committed | [phase.md](03-implement/phase.md) |
| 4 | 04-deliver | Review and Deliver | Review the finished branch, do the manual checks and prepare the pull request text | [phase.md](04-deliver/phase.md) |

## Stages

All stages in run order, grouped by phase. The phase file is the source of truth.

| Phase | Sequence | ID | Name | Description | Stage file |
|---|---|---|---|---|---|
| 01-define-foundation | 1 | 01-collect-inputs | Collect Inputs | Gather the sources and agree what to read | [stage.md](01-define-foundation/01-collect-inputs/stage.md) |
| 01-define-foundation | 2 | 02-analyze-and-clarify | Analyze and Clarify | Read the focused sources and the repository, then resolve gaps | [stage.md](01-define-foundation/02-analyze-and-clarify/stage.md) |
| 01-define-foundation | 3 | 03-write-spec | Write Spec | Write the foundation spec and check it | [stage.md](01-define-foundation/03-write-spec/stage.md) |
| 02-plan-implementation | 1 | 01-write-plan | Write Plan | Write the implementation plan and check it | [stage.md](02-plan-implementation/01-write-plan/stage.md) |
| 02-plan-implementation | 2 | 02-plan-tests | Plan Tests | Map every acceptance criterion to a check | [stage.md](02-plan-implementation/02-plan-tests/stage.md) |
| 03-implement | 1 | 01-prepare-workspace | Prepare Workspace | Create the branch and record the starting state of the checks | [stage.md](03-implement/01-prepare-workspace/stage.md) |
| 03-implement | 2 | 02-implement-work-items | Implement Work Items | Code each work item, then summarize and check the result | [stage.md](03-implement/02-implement-work-items/stage.md) |
| 04-deliver | 1 | 01-review-code | Review Code | Review the whole branch and fix blocking findings | [stage.md](04-deliver/01-review-code/stage.md) |
| 04-deliver | 2 | 02-run-manual-checks | Run Manual Checks | Guide you through each manual check and fix defects | [stage.md](04-deliver/02-run-manual-checks/stage.md) |
| 04-deliver | 3 | 03-prepare-pull-request | Prepare Pull Request | Run the final checks and write the pull request text | [stage.md](04-deliver/03-prepare-pull-request/stage.md) |
| 04-deliver | 4 | 04-address-review-feedback | Address Review Feedback | Turn review comments into fix commits and draft replies until the pull request is merged | [stage.md](04-deliver/04-address-review-feedback/stage.md) |

## Completion criteria

The workflow is done when:

- [ ] All phases are complete.
- [ ] Every acceptance criterion in `foundation-spec.md` passes.
- [ ] `pull-request.md` is approved.
- [ ] Every review comment has an outcome.
- [ ] You said the pull request is merged.
