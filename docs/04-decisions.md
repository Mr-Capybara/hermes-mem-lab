# Decision Log

This file records lightweight architecture and project decisions.

Use the template in [templates/decision-record.md](templates/decision-record.md) for substantial decisions.

## DR-0001: Keep Long-Running Project State in Repository Docs

Date: 2026-07-07

Status: accepted

Decision:

Maintain project state in repository documents so future Codex sessions can resume without relying on chat history.

Context:

The project is a long-running exploration of agent memory systems and cannot be completed in one session.

Consequences:

- Every substantial session should update the project status.
- Architectural choices and experiment results should be recorded as they happen.
- Documentation becomes part of the research artifact, not just project overhead.

## DR-0002: Confirm Hermes Source Before Deployment

Date: 2026-07-07

Status: accepted

Decision:

Do not clone or install a Hermes project until the exact upstream repository or internal source is confirmed.

Context:

The workspace is empty and public search results do not uniquely identify the Hermes agent base described by the user.

Consequences:

- Deployment is briefly blocked on source confirmation.
- This avoids building the project around the wrong Hermes implementation.

## DR-0003: Initialize This Workspace as a Git Repository

Date: 2026-07-07

Status: accepted

Decision:

Use a local git repository for the project workspace.

Context:

The project is expected to run across many sessions and accumulate code, experiments, decisions, and evaluation results.

Consequences:

- Documentation and implementation changes can be reviewed and checkpointed.
- Future sessions can inspect change history when needed.
- Large experiment outputs should stay ignored unless a specific result should be preserved.
