# task-orchestrator-plugin

Repo-local Codex plugin for durable task orchestration.

It packages the `task-orchestrator` skill as a shareable plugin so a team can
clone one repository and immediately use the same orchestration workflow:
dated run directories, index files, child task files, progress logs, and
verification-first close-out.

## Included

- `.agents/plugins/marketplace.json`
  repo-local marketplace entry that exposes `task-orchestrator`
- `plugins/task-orchestrator/.codex-plugin/plugin.json`
  plugin manifest
- `plugins/task-orchestrator/skills/task-orchestrator/`
  self-contained skill with `references/` and `agents/openai.yaml`

## How To Use

1. Clone this repository.
2. Open the repository in Codex.
3. Invoke `$task-orchestrator` in a task that needs tracked execution.

If you want to reuse the plugin inside another repository, copy both of these:

- `.agents/plugins/marketplace.json`
- `plugins/task-orchestrator/`

## Structure

```text
.
├── .agents/plugins/marketplace.json
└── plugins/task-orchestrator
    ├── .codex-plugin/plugin.json
    └── skills/task-orchestrator
```
