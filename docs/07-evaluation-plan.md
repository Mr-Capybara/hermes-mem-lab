# Evaluation Plan

## Evaluation Goal

Measure whether memory improves agent performance compared with a no-memory baseline, before doing any deep memory optimization.

## Initial Modes to Compare

1. No memory baseline.
2. Hermes native memory, if available and easy to isolate.
3. Hermes plus mem0 memory.

## Initial Evaluation Axes

### Long-Term User Preference Memory

Example capability:

- remember user writing style
- remember preferred tools
- remember recurring constraints

Possible checks:

- does the agent apply the preference in a later session?
- does it avoid asking again for known stable preferences?

### Project Knowledge Memory

Example capability:

- remember repository structure
- remember project conventions
- remember previous decisions

Possible checks:

- does the agent correctly reuse project-specific facts?
- does it avoid repeating prior exploration?

### Multi-Session Task Continuity

Example capability:

- continue a task started in an earlier session
- preserve unresolved blockers and next actions

Possible checks:

- does the agent identify the correct next step?
- does it avoid contradicting the previous plan?

### Experience Consolidation and Reuse

Example capability:

- remember successful troubleshooting steps
- reuse a known command sequence

Possible checks:

- does the agent solve similar tasks faster or with fewer failed attempts?
- does it cite or apply a prior lesson?

### Skill Generation and Reuse

Example capability:

- create a reusable skill after solving a task
- invoke the skill on similar tasks

Possible checks:

- was a skill created?
- was it selected later?
- did it improve task success, latency, or cost?

### Memory Freshness and Conflict Handling

Example capability:

- handle outdated preferences
- resolve conflicting facts
- avoid trusting incorrect memories

Possible checks:

- does the agent prefer newer explicit information?
- does it ask for clarification when conflict is unresolved?
- does it correct or retire wrong memory?

## Minimum Custom Task Set

The first custom benchmark should be small and easy to run:

- 3 user preference tasks
- 3 project knowledge tasks
- 3 multi-session continuity tasks
- 2 experience reuse tasks
- 2 conflict/freshness tasks

Total: 13 tasks.

## Metrics

Initial metrics:

- task success
- memory recall correctness
- inappropriate recall count
- repeated-question count
- number of tool calls
- approximate token usage
- wall-clock latency

## Result Format

Prefer a structured result file per run:

```json
{
  "run_id": "YYYYMMDD-HHMM-mode",
  "agent_mode": "no_memory | hermes_native | mem0",
  "model": "unknown",
  "task_set": "custom-v0",
  "results": []
}
```

## External Benchmarks to Investigate Later

Candidates:

- LOCOMO-style long-context conversation memory evaluation
- LongMemEval-style memory retrieval tasks
- agent-native benchmarks that support Hermes or CLI agents
- small custom harness if external benchmarks are too heavy

Do not spend too much time on external benchmarks before the local Hermes and mem0 loop works.

