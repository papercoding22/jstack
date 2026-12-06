# AGENTS.md

The main instruction source for AI agents in this repository. Read it at the start of every session.

## Start of session

1. Read this file.
2. Read [README.md](README.md) to understand the project and folder structure.
3. Inspect the files relevant to your task before proposing changes. If they disagree with the docs, say so.

## Keeping docs current

- Record project information and folder structure in README.md as they are decided.
- Record rules for agents in this file.

## Output templates

Every output document has a template. An output document is a file produced by following a process, stage, phase or workflow, such as `feature-spec.md`.

- Templates live in `engine/templates/`, grouped in topic folders. A template has the same file name as the output it makes, such as `feature-spec.md`.
- If an output's file name changes per use, its template is named for the kind of output. Examples: `process-handoff.md` for `handoffs/<taskId>.attempt-<n>.md`, with `.round-<r>` and `.<itemId>` added when a stage has rounds or a task is repeated, `process.md` for `processes/<process-id>.md`, and `clarification-report.md` for the report of `clarify-gaps`.
- Before writing an output document, copy its template and fill it in.
- If no template exists, propose one and get approval before writing the document.
- Templates follow the document format below.

## Document format

Every document starts with this skeleton, in this order:

```markdown
# Title

> Purpose: one sentence that says what this document is for.
>
> Owner: <name> | Last reviewed: YYYY-MM-DD   <!-- only for docs that can go stale -->

## Table of Contents

- [TL;DR](#tldr)
- [Background Context](#background-context)
- [Section name](#section-name)

## TL;DR

The key point in 1-3 sentences.

## Background Context

Only what the reader needs to understand the rest.

## Section name

The body.
```

Files that are only for agents or only list things do not need the skeleton: `AGENTS.md`, `CLAUDE.md`, `README.md`, `engine/workflows/workflows.md` and every `SKILL.md`.

## Skills

- Write each skill once, in `.agents/skills/<name>/SKILL.md`, where Codex reads it. Link it from `.claude/skills/<name>`, where Claude Code reads it: `ln -s ../../.agents/skills/<name> .claude/skills/<name>`.
- A skill only points to the engine files. Keep rules in the engine, not in a skill.

## Writing style

- Use simple, clear English: short sentences and plain words.
- Be minimal. Lead with what truly matters. Do not over-explain or over-engineer.
- Explain from first principles when a concept is new. Define a term before you use it.
- Use a practical engineering example when it makes the idea clearer.
- Add a visual only when it explains better than text.
