# jstack

## Folder structure

```text
.
├── .agents/
│   └── skills/         # Agent skills, read by Codex. Each skill is a folder with SKILL.md
│       └── run-workflow/   # Run or resume an engine workflow on one feature folder
├── .claude/
│   ├── settings.json   # Claude Code project settings
│   └── skills/         # Links to the skills in .agents/skills, read by Claude Code
├── .gitignore          # Files git does not track
├── AGENTS.md           # Main instructions for AI agents
├── CLAUDE.md           # Imports AGENTS.md
├── README.md           # Project and folder structure (this file)
├── docs/               # How this repository uses the engine
│   └── feature.md      # What a feature is and where its folder lives
├── draft.md            # Draft notes
├── engine/             # AI Agent Workflow Engine: definitions, templates, docs and the orchestrator and executor rules (see engine/README.md)
├── project/            # Release management: releases and the current one
│   └── <release>/      # One folder per release
│       ├── assets/     # Release-level files
│       └── <app>/      # One folder per app worked on in the release
│           ├── assets/ # App-level files
│           └── <feature>/  # One folder per feature built for the app
│               ├── assets/                 # Feature-level files
│               ├── notes.md                # Your extra context (optional)
│               ├── <phase-id>/<stage-id>/  # Outputs, grouped by the phase and stage that produce them
│               └── workflow/<workflow-id>/<run-id>/  # Records of runs of a workflow on this feature
└── repos/              # Cloned repositories we need to work on (contents not tracked)
```

`assets/` folders store supporting files such as PDFs, spreadsheets and images (for example, exports from Figma). Put each file at the narrowest level that covers everything using it. `assets` is a reserved name, so no app or feature can be called that.

Outputs and run records are described in [engine/README.md](engine/README.md) and [docs/feature.md](docs/feature.md).

Document each new folder and its responsibility here when it is added. Releases, apps and features follow the placeholders above and do not need their own entries.
