# Stage Plan

## Stage 0: Project Initialization

Status: in progress

Goals:

- inspect the workspace
- create durable project documentation
- record current assumptions and unknowns
- identify exact Hermes source and deployment method
- identify mem0 installation path

Exit criteria:

- docs structure exists
- current status and TODO are explicit
- Hermes upstream/source is confirmed
- first deployment path is selected

## Stage 1: Local Hermes Deployment

Status: pending

Goals:

- clone or import Hermes into `third_party/` or another documented location
- install dependencies
- run a minimal local Hermes agent
- verify user dialogue works
- verify task execution and tool calling work
- identify Hermes's native memory implementation and storage format

Suggested deliverables:

- deployment notes
- environment variables template
- minimal run command
- smoke test transcript
- notes on Hermes extension points

Exit criteria:

- a future session can start Hermes locally from documented steps
- a minimal smoke test passes
- native memory behavior is understood well enough to design a baseline

## Stage 2: mem0 Integration Prototype

Status: pending

Goals:

- deploy mem0 locally or as a library dependency
- build a minimal adapter between Hermes and mem0
- support memory write and retrieval in at least one user conversation flow
- make memory behavior configurable so no-memory and mem0 modes can be compared

Suggested deliverables:

- adapter design note
- integration code
- memory storage location
- smoke tests for write and recall
- config toggles for memory on/off

Exit criteria:

- Hermes can run with mem0-backed memory
- Hermes can run with memory disabled
- the same task can be executed under both modes

## Stage 3: Evaluation Harness and Task Set

Status: pending

Goals:

- define memory evaluation dimensions
- create a small custom task suite
- evaluate no-memory baseline vs mem0 integration
- optionally evaluate Hermes native memory as another baseline
- record metrics and traces

Suggested deliverables:

- benchmark task format
- runner script
- result schema
- first evaluation report

Exit criteria:

- at least one reproducible memory benchmark can be run locally
- results include no-memory and memory-enabled modes
- failure cases are recorded for future memory-system tuning

## Deferred Stages

### Stage 4: Memory Optimization

Not active yet.

Possible directions:

- retrieval policy tuning
- memory consolidation
- conflict resolution
- expiry and freshness handling
- skill-memory interaction
- cost and latency optimization

### Stage 5: Real-Scenario Validation

Not active yet.

Possible directions:

- internal company-agent scenarios
- task continuity across real projects
- domain knowledge memory
- production-like security and governance constraints

