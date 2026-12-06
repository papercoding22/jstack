# Engine AGENTS.md

The main instruction source for AI agents working in `engine/`.

## Start of session

1. Read this file.
2. Read [README.md](README.md) to understand the engine folder structure, and [ARCHITECTURE.md](ARCHITECTURE.md) to understand how the engine works.
3. When asked to run or resume a workflow, follow [orchestrator.md](orchestrator.md).
4. When running a process for a task, follow [executor.md](executor.md).

## Running a workflow

- Follow the definitions as they are. Do not edit anything in `engine/` during a run. If you find a gap or an error, record it in the run's History, finish the work you can, and list the fix in your last message.
- Write only in `<feature-folder>` and in `<repo>` on the feature branch. Never touch other features, other repos, or the branch the work started from.
- Never push, force, amend or rebase. Never post a reply or a comment for a person. Write the text and let the person send it.
- Never put a secret, token or password in a file. Do not paste one from a source.
- If an output has no template in `engine/templates/`, propose one and get approval before you write the output.
- Do not change an approved output. Only the orchestrator may, and only as [orchestrator.md](orchestrator.md) says.
- When blocked, ask the person and wait. Do not guess a missing answer or skip a required step.

## Changing the engine

When you add, change, move, rename or remove a file in `engine/`:

- Copy the right template from `engine/templates/` for any new definition. New templates and definitions start from the skeleton in [templates/document.md](templates/document.md).
- Keep the engine free of where it is used. Name only `<feature-folder>` and `<repo>`, never a path or folder outside `engine/`.
- Keep the pieces that describe the same thing in step: a stage's tables, its phase file, and `workflow.md`; a process and the stage values that use it; a template and the docs that describe it.
- Update the folder tree and lists in [README.md](README.md).
- Raise the `version` of a workflow or process when its behavior changes: tasks, order, inputs, outputs or rules. A wording fix keeps the version.
- Do not add an orchestrator, a handoff type or a task with more than one process. The model is fixed. Discuss a change to it first.
- Before you finish, check that links work, task IDs are unique within the workflow, every process in `processes/` is used or you say why not, and the README tree matches the disk.
