---
name: run-workflow
description: Run or resume a jstack engine workflow, such as build-fe-feature, on one feature folder. Use when the person asks to run, start, resume or continue a workflow, or types run-workflow with a workflow ID and a feature path like v1.2.0/admin/price-sort.
---

# Run workflow

Start or resume one run of a workflow from `engine/` on one feature folder. This skill only finds the entry point. The rules live in the engine files, so do not add rules here.

## Arguments

`<workflow-id> <release>/<app>/<feature>`, for example `build-fe-feature v1.2.0/admin/price-sort`.

If the workflow ID is missing, list the workflows in `engine/workflows/workflows.md` and ask which one. If the feature path is missing, ask for it.

## Steps

Paths are relative to the repository root.

1. Read `engine/AGENTS.md` and follow it for the whole run.
2. Check that `engine/workflows/<workflow-id>/workflow.md` exists. If it does not, list the workflows in `engine/workflows/workflows.md` and stop.
3. Check that `project/<release>/<app>/<feature>/` exists. If it does not, show the path and ask whether to create it. Create only the folders.
4. Follow `engine/orchestrator.md` from "Start a run", with `project/<release>/<app>/<feature>/` as the feature folder and `repos/<app>` as the repository, as "Running the engine" in the root `AGENTS.md` maps them. It decides whether to start a new run or resume an unfinished one, and it shows progress.
