# Feature

> Purpose: explain what a feature is in this repository, and where its folder lives.
>
> Owner: Trung | Last reviewed: 2026-12-06

## Table of Contents

- [TL;DR](#tldr)
- [Background Context](#background-context)
- [What makes a good feature](#what-makes-a-good-feature)
- [Entity properties](#entity-properties)
- [Where a feature lives](#where-a-feature-lives)
- [Feature spec](#feature-spec)
- [Feature and workflow](#feature-and-workflow)

## TL;DR

A feature is one change in an app that gives its users something they can notice and use. It can be described, built, checked and released on its own.

## Background Context

A release is a set of changes delivered together. It covers one or more apps, such as `admin`, `webapp` or `mobile`. Each app's work in a release is split into features.

## What makes a good feature

- **Useful:** a user can say what they can now do.
- **Bounded:** what is in and out of scope is clear.
- **Checkable:** each expected behavior can pass or fail.
- **One app:** if two apps change, make one feature in each and link them.

| Example | Is it a feature? |
|---|---|
| Sort the product list by price | Yes |
| Rebuild the whole admin app | No. Too big; split it |
| Rename a variable | No. Users notice nothing |
| Fix a wrong price order | No. It is a bug; use the `fix-bug` workflow |

A feature may add something new or change existing behavior. It can affect several screens.

## Entity properties

Think of `feature` as a database table. Each feature is one row, and each property is a column. The values are written in YAML, a simple `key: value` text format, in the header of `feature-spec.md`.

| Property | Type | Required | Key | Meaning |
|---|---|---|---|---|
| `releaseId` | string | yes | Primary key, foreign key to `release.id` | Taken from the folder path |
| `appId` | string | yes | Primary key, foreign key to `app.id` | Taken from the folder path |
| `featureId` | string | yes | Primary key | Same as the folder name; unique within its release and app |
| `name` | string | yes | | Readable name |
| `affectedScreens` | list of strings | yes | | Every page or screen the feature adds or changes |
| `status` | `draft`, `approved` | yes | | Approval state of the feature spec, not build progress |
| `approvedBy` | string | when approved | | Who approved the spec; empty while draft |
| `approvedAt` | date, `YYYY-MM-DD` | when approved | | When it was approved; empty while draft |

A primary key identifies one row; here it is `releaseId`, `appId` and `featureId` together. A foreign key points to a row in another table.

Example row, from `project/v1.0.0-example/admin/`:

```yaml
featureId: "add-price-sort-product-list"
name: "Price Sorting on Product List"
affectedScreens:
  - "Product list"
status: draft
approvedBy: ""
approvedAt: ""
```

Relationships: each feature belongs to one release and one app. The `release` and `app` entities are not documented yet.

## Where a feature lives

```text
project/<release>/<app>/<feature>/
├── assets/                     # Designs, documents and images
├── notes.md                    # Your extra context (optional)
├── workflow/                   # Runs of workflows on this feature
└── <phase-id>/<stage-id>/      # Outputs, grouped by the phase and stage that produce them
    └── <output>.md
```

Example, after running `build-fe-feature`:

```text
01-define-feature/
├── 01-collect-inputs/feature-sources.md      # What the agent should read and skip
├── 01-collect-inputs/design-snapshots/       # Metadata and a screenshot of each Figma frame read, to notice design changes
├── 02-analyze-and-clarify/feature-discovery.md  # What was learned from the sources
└── 03-write-spec/feature-spec.md             # What the feature must do
02-plan-implementation/
├── 01-explore-codebase/codebase-findings.md  # What the code shows
├── 02-write-plan/implementation-plan.md      # How it will be built
└── 03-plan-tests/test-plan.md                # How it will be checked
```

An output is saved in the stage that produces it, even if later stages use it. Inputs from you (`notes.md`, `assets/`) stay at the top. Phase and stage IDs come from the workflow, so two workflows with the same phase ID would share a folder; give phases unique IDs.

The agent creates the Markdown files as work progresses. Name the folder after the change in lowercase with hyphens, for example `add-price-sort-product-list`.

## Feature spec

The feature spec is the agreed description of the feature: its behavior, rules, screens and acceptance criteria. A person approves it before planning starts. Use [the template](../engine/templates/workflow-outputs/feature-spec.md).

## Feature and workflow

A feature is **what** you build. A [workflow](../engine/docs/workflow-entities/workflow.md) is **how** you build it.

For a front-end feature, use [build-fe-feature](../engine/workflows/build-fe-feature/workflow.md). Its first [phase](../engine/docs/workflow-entities/phase.md) produces the feature spec.
