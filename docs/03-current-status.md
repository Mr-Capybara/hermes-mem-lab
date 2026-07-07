# Current Status

Last updated: 2026-07-07

## Workspace Inspection

- Working directory: `/Users/yinzehua/code/hermes-mem-lab`
- Initial state: empty directory
- Git state at first inspection: not a git repository
- Existing project files before initialization: none

## What Was Done

- Created a documentation structure for long-running project continuity.
- Captured the project scope, phase plan, rules, deployment notes, evaluation plan, and record templates.
- Added a basic `.gitignore` for secrets, dependencies, caches, and large experiment outputs.
- Initialized a local git repository for tracking project evolution.

## Active TODO

1. Confirm the exact Hermes upstream repository or internal source.
2. Clone or import Hermes into a documented location, likely `third_party/hermes/`.
3. Identify Hermes runtime requirements and minimal local run command.
4. Install or clone mem0 after the Hermes deployment shape is clear.
5. Create `.env.example` once required keys and providers are known.
6. Run the first Hermes smoke test.
7. Record Hermes native memory behavior and storage format.

## Open Questions

- Which exact Hermes project should be used?
  - The user described Hermes as a lightweight, modifiable agent base with its own memory system.
  - Public search results for "Hermes Agent" are not yet enough to safely identify the canonical repository.
- Should external dependencies be vendored as git submodules, plain clones under `third_party/`, or installed as package dependencies?
- Which model provider should be used for local smoke tests?
- Should the first mem0 deployment use the public Python package, source checkout, or a local service setup?

## Current Blockers

- Hermes cannot be deployed safely until the exact upstream/source is confirmed.
- Network access or user approval may be required to clone repositories or install packages.

## Next Recommended Action

Confirm the Hermes repository/source, then deploy Hermes first. After Hermes can run a minimal conversation/task loop, add mem0 as an external memory adapter and preserve no-memory mode as a baseline.
