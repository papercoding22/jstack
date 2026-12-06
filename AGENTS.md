# AGENTS.md

The main instruction source for AI agents in this repository.

## Start of session

1. Read [README.md](README.md) to understand the project and folder structure.
2. Inspect the files relevant to your task before proposing changes. If they disagree with the docs, say so.

## Principles

Apply these principles when you change the engine or write code. They come from [pstack](https://github.com/cursor/plugins/tree/main/pstack/skills): the full text of each is its `principle-<name>` skill, such as `principle-laziness-protocol`. Read the full text before you apply a principle, when your tools can reach it.

| Principle | Reach for it when |
|---|---|
| Laziness Protocol | sizing a change. Make the smallest change that solves the problem |
| Subtract Before You Add | adding to a definition. First remove what is dead or repeated |
| Encode Lessons in Structure | writing the same rule a second time. Turn it into a field, a flag, a template column or a check |
| Model the Domain | a rule lives only in prose. Give it a table, a column or a status value |
| Make Operations Idempotent | a step can be cut off or retried. The next run converges from what the files show |
| Separate Before Serializing Shared State | two actors could write one file or branch. Give each its own |
| Guard the Context Window | a task reads a lot. Delegate the reading and keep summaries in the main session |
| Prove It Works | a change is about to be called done. Check the real file, run or diff |
| Fix Root Causes | something went wrong. Fix it where it started |
| Attack the Premise | two fixes failed the same way. Test the assumption they share |

When you propose or summarize a change, name the principle behind each decision.

## Acting and asking

- When the person asks for a change, edit the files without asking again.
- Ask first before you commit, push, delete a file, or change the engine's model (its roles, the handoff, or the rule of one process per task), unless the person asked for that exact action.
- Leave `.claude/settings.json` out of commits unless the person asks for it.

## Commits

- One commit per independent change.
- The subject says what changed, in the imperative, with no task, item or ticket IDs and no tool names. The body says why, then lists what changed.

## Keeping docs current

- Record project information and folder structure in README.md as they are decided.
- Record repo-wide rules for agents in this file. Record rules for running or changing the engine in [engine/AGENTS.md](engine/AGENTS.md).

## Document format

Every new document starts from the skeleton in [engine/templates/document.md](engine/templates/document.md). These files do not need it, and no others: every `AGENTS.md`, `CLAUDE.md`, `README.md` and `SKILL.md`, and `engine/workflows/workflows.md`.

## Running the engine

The engine in `engine/` knows only two places by name. In this repository they are:

| Engine name | Path here |
|---|---|
| `<feature-folder>` | `project/<release>/<app>/<feature>/` |
| `<repo>` | `repos/<app>` |

Give both paths when you start a run.

## Skills

- Write each skill once, in `.agents/skills/<name>/SKILL.md`, where Codex reads it. Link it from `.claude/skills/<name>`, where Claude Code reads it: `ln -s ../../.agents/skills/<name> .claude/skills/<name>`.
- A skill only points to the engine files. Keep rules in the engine, not in a skill.

## Writing style

- Use short sentences and plain words.
- Lead with what matters.
- Define a term before you use it.
- Add an example or a visual when it explains better than text.
