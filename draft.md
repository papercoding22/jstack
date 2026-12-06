```
engine/
├── orchestrator.md         # Rules: pick, dispatch, advance, resume
├── executor.md             # Rules: run Steps, record the handoff
├── workflows/
│   └── build-feature.yaml  # Phases, Stages, Tasks, dependencies
├── processes/
│   └── implement-api.md    # Steps and acceptance criteria
└── templates/
    ├── execution.yaml
    └── handoff.md

project/<release>/<app>/<feature>/runs/<execution-id>/
├── execution.yaml          # Status, active Phase and Stage
├── definition/             # Copy of workflow and processes used
└── handoffs/
    └── api.attempt-1.md    # One per Process Execution
```