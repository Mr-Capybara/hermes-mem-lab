# Hermes Memory Lab

This repository is the working area for a long-running exploration project on agent memory systems and self-improving agents.

The current phase focuses only on:

1. Deploying and running a local Hermes-based agent.
2. Integrating an extensible memory layer, starting with mem0.
3. Building or adopting evaluation scenarios to compare memory-enabled agents against no-memory baselines.

Later phases, such as memory-system optimization and production hardening, are intentionally out of scope for now.

## Quick Start for Future Codex Sessions

Read these files first, in order:

1. [Project Brief](docs/00-project-brief.md)
2. [Current Status](docs/03-current-status.md)
3. [Stage Plan](docs/01-stage-plan.md)
4. [Project Rules](docs/02-project-rules.md)
5. [Deployment Notes](docs/06-deployment.md)

Then continue from the active TODO list in [Current Status](docs/03-current-status.md).

## Repository Layout

```text
.
├── README.md
├── docs/
│   ├── 00-project-brief.md
│   ├── 01-stage-plan.md
│   ├── 02-project-rules.md
│   ├── 03-current-status.md
│   ├── 04-decisions.md
│   ├── 05-experiment-log.md
│   ├── 06-deployment.md
│   ├── 07-evaluation-plan.md
│   └── templates/
│       ├── decision-record.md
│       └── experiment-record.md
├── experiments/
│   └── README.md
├── scripts/
│   └── README.md
└── third_party/
    └── README.md
```

## Current State

The workspace has been initialized with project documentation only. Hermes and mem0 are not deployed yet.

Before cloning or installing Hermes, confirm the exact upstream repository or internal source. mem0 can likely be installed from its public package or source repository once the local agent deployment strategy is decided.

