# Project Brief

## Long-Term Goal

Build a mature, stable, reusable agent memory system design through iterative engineering and evaluation.

The target system should eventually support:

- local agent operation
- user conversations
- task execution
- tool calling
- automated evaluation
- long-term memory
- experience consolidation
- skill storage and reuse
- measurable comparison against no-memory baselines

## Current Phase Scope

Only the first three major goals are active:

1. Deploy and run a local agent based on Hermes.
2. Integrate a memory system, starting from mem0.
3. Construct or adopt evaluation scenarios for measuring memory effectiveness.

The following are explicitly deferred:

- deep memory-system tuning
- advanced memory optimization
- internal company-agent validation
- production hardening
- large-scale benchmark automation

## Initial Technical Direction

### Agent Base

Hermes is the preferred agent base because it is expected to be light, modifiable, and suitable as an experimental platform.

Hermes's built-in memory system should be treated as:

- a baseline
- a reference implementation
- a possible future integration point with mem0

### Memory Layer

mem0 is the starting memory layer because it is designed as an independent memory system that can be integrated into agents and later optimized.

### Evaluation Directions

Initial evaluation should cover:

- no memory vs memory
- long-term user preference memory
- project knowledge memory
- multi-session task continuity
- experience consolidation and reuse
- skill generation and reuse
- expired, conflicting, or incorrect memory handling
- external memory benchmarks where practical
- small custom task sets where external benchmarks are too heavy

## Collaboration Requirements

This is a long-running project. Every working session should leave enough state for a future Codex session to continue without losing context.

At minimum, update:

- [Current Status](03-current-status.md) when task state changes
- [Decision Log](04-decisions.md) when a technical choice is made
- [Experiment Log](05-experiment-log.md) when an experiment or benchmark run happens
- [Deployment Notes](06-deployment.md) when setup steps are discovered or changed

