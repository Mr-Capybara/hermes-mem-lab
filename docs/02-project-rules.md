# Project Rules

## Continuity Rules

- Keep project state in repository documents, not only in chat history.
- Update [Current Status](03-current-status.md) before ending any substantial session.
- Add a decision record when choosing a dependency, architecture, storage backend, benchmark, or integration path.
- Add an experiment record whenever running a benchmark, smoke test, or exploratory comparison.
- Prefer small, reproducible increments over large implicit changes.

## Engineering Rules

- Keep Hermes and mem0 integration loosely coupled at first.
- Preserve a no-memory baseline.
- Preserve Hermes native memory as either a baseline or reference unless it becomes clearly irrelevant.
- Do not optimize memory behavior before the basic deployment and evaluation loop works.
- Keep configuration explicit so runs are comparable.
- Record exact commands, environment assumptions, and commit/package versions.

## Repository Rules

- Put external source checkouts under `third_party/` unless a different layout is explicitly recorded.
- Put local helper scripts under `scripts/`.
- Put experimental tasks, fixtures, and result files under `experiments/`.
- Do not commit secrets or real API keys.
- Use `.env.example` for required environment variables once deployment begins.

## Evaluation Rules

- Every evaluation should state:
  - agent mode
  - memory backend
  - model/provider
  - task set
  - number of sessions
  - scoring method
  - known limitations
- Prefer deterministic checks where possible.
- Use LLM-as-judge only when deterministic checks are insufficient, and record the judge model and prompt.
- Keep raw traces or summaries sufficient for later debugging.

## Safety Rules

- Treat persistent memory, generated skills, scheduled jobs, and filesystem writes as separate risk surfaces.
- Do not enable broad filesystem, shell, network, or credential access for the agent before the local smoke tests are understood.
- For early experiments, use toy data and revocable credentials only.

