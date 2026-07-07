# Deployment Notes

## Current Deployment Status

Hermes and mem0 are not deployed yet.

The workspace has only project documentation at this point.

## Intended Local Layout

Unless a better layout is chosen later:

```text
third_party/
├── hermes/
└── mem0/
```

Alternative:

- keep Hermes as source under `third_party/hermes/`
- install mem0 as a Python package if it is only used as a library
- record exact package version in this file

## Hermes Deployment Plan

Pending source confirmation.

Once the exact repository/source is known:

1. Record source URL and selected version/commit.
2. Clone or import Hermes into `third_party/hermes/`.
3. Read its installation docs.
4. Identify runtime language, package manager, and required services.
5. Create `.env.example` for non-secret configuration.
6. Run minimal local startup.
7. Run smoke tests:
   - basic user dialogue
   - task execution
   - tool calling
   - native memory write/read if available
8. Record commands and results here.

## mem0 Deployment Plan

Pending Hermes integration shape.

Initial options:

1. Install mem0 as a package dependency.
2. Clone mem0 source into `third_party/mem0/`.
3. Run mem0 as a service if required by the chosen setup.

First integration should aim for:

- explicit memory on/off toggle
- write memory after conversation/task events
- retrieve memory before agent response/task planning
- log memory operations for evaluation

## Environment Variables

No environment variables have been finalized yet.

Expected categories:

- model provider API keys
- embedding provider API keys or local embedding config
- memory database path/URL
- agent runtime config
- evaluation output directory

Create `.env.example` once exact dependencies are known.

