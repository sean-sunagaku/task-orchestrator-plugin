---
name: task-orchestrator
description: Turn plans and large tasks into file-backed task systems, create a fresh dated run directory for each orchestration run, split parent work into smaller task files, track status, blockers, decisions, and verification in those files, and continue into execution with worker and validator subagents when parallel implementation or independent validation improves throughput or confidence. Use when a request involves phased delivery, task breakdown, explicit progress tracking, blocker management, or coordinating implementation and validation from a shared task ledger.
---

# Task Orchestrator

## Overview

Use this skill to take a plan, turn it into an executable file-based ToDo system, and keep going into implementation. For each new orchestration run, create a fresh dated task directory derived from the current task goal, place one index file plus all child task files inside it, keep progress written down continuously, and use multi-agent only when it genuinely reduces waiting or improves validation quality.

When this skill uses subagents, always spawn them with `model: gpt-5.4` and `reasoning_effort: xhigh` unless the user explicitly requests a different model or reasoning level.
For long-running work, write explicit checkpoints into `Progress Log` at each meaningful milestone and at least every 30-60 minutes while execution continues.

## Implementation Defaults

- If a repo-local tasks root already exists, create or reuse the current run under that root as `<YYYY-MM-DD>-<task-slug>`.
- Reuse an existing run directory for the same task in the current branch/session instead of creating duplicates.
- When `codex` CLI is available, prefer concrete subagent invocations over vague delegation. Use bounded prompts, explicit write scopes, and `gpt-5.4` with `xhigh` reasoning.
- Default close-out pattern for implementation-heavy child tasks:
  1. worker subagent or main agent implements the bounded slice
  2. task file is updated with touched files and decisions
  3. validator subagent checks the requested behavior before status changes to `done`
- If no subagent mechanism is available, record that constraint in the task file and continue single-agent rather than silently skipping validation ownership.

## Core Workflow

### 1. Ground the work

- Inspect the repo, current plan, and any existing task files before creating new ones.
- Extract the goal, success criteria, main constraints, and obvious risks.
- Decide where the task files should live. Prefer an existing repo-local tasks directory when one exists.
- Before creating the index, create a new run directory under that tasks root.
- Name the run directory as `<YYYY-MM-DD>-<task-slug>`.
- Derive `task-slug` from the current task's core goal in lowercase hyphen-case. Keep it short, descriptive, and stable for the run.
- If a matching run directory for the same task already exists in the current branch/session, reuse it instead of creating a duplicate.

### 2. Create or refresh the index

- Maintain one index-style file that shows:
  - task IDs
  - titles
  - status
  - dependencies
  - owners or agent roles when relevant
  - file paths
  - notes or next action
- If there is no index file yet, create it inside the new run directory before creating child task files.
- Use [references/index-file-format.md](references/index-file-format.md) for the structure.

### 3. Split large work into task files

- Create a child task file when a task:
  - spans multiple subsystems
  - contains more than a few distinct steps
  - needs separate validation or review
  - could become blocked independently
- Keep each child task independently completable when practical.
- Use [references/decomposition-rules.md](references/decomposition-rules.md) to decide whether to split further.
- Use [references/task-file-schema.md](references/task-file-schema.md) for the file format.

### 4. Decide single-agent or multi-agent

- Default to single-agent execution.
- When the user explicitly asks for subagents or when the workflow requires parallel implementation, prefer splitting the work into disjoint implementation slices and assign them to worker subagents.
- Use multi-agent only when at least one of these is true:
  - independent tasks can run in parallel
  - implementation and validation can proceed separately
  - blocker investigation can happen off the critical path
  - review can run without blocking the next local step
- Do not parallelize tightly coupled edits just to appear fast.
- When spawning subagents for this skill, always use `gpt-5.4` with `xhigh` reasoning effort unless the user explicitly overrides that choice.
- For implementation delegation, assign each worker a bounded write scope and tell it not to revert or overwrite edits from other workers.
- Use [references/multi-agent-playbook.md](references/multi-agent-playbook.md) for role patterns and handoff rules.

### 5. Execute while updating files continuously

- Before starting a task, update the index and set the task file status to `doing`.
- If a child task is implementation-heavy and has a disjoint write scope, prefer starting a worker subagent for that slice before doing overlapping local edits.
- Record concise progress notes during execution:
  - what changed
  - which files were touched
  - what decisions were made
  - what is still unresolved
- For long-running tasks, append a checkpoint to `Progress Log` at every meaningful milestone and at least every 30-60 minutes until the task is closed or blocked.
- If the task grows, split it into additional child task files and update the parent task and index immediately.
- Use [references/status-blocker-policy.md](references/status-blocker-policy.md) for status and blocker handling.

### 6. Validate proportionally

- Run validation that matches the risk of the change.
- Record validation evidence in the task file, not only in the final chat reply.
- For each child task that reaches implementation-complete status, prefer launching a dedicated `Validator` subagent to check whether the requested behavior is actually implemented before marking the task `done`.
- Use `Validator` and `Reviewer` subagents for quality checks whenever they can run independently without conflicting write scopes. Prefer read-only validation unless a bounded fix scope is explicitly assigned.
- Give validator subagents a concrete validation target such as "confirm TASK-03 is implemented", the relevant files or artifacts, and the specific commands or browser flows they should use.
- Merge the validator's result back into the task file `Verification` section and update status immediately if the validator finds a gap.
- If validation is required but cannot run, mark the task `blocked` or leave it `doing` with a clear reason.
- Use [references/verification-log-format.md](references/verification-log-format.md) for what to log.

### 7. Close tasks cleanly

- Mark a task `done` only after:
  - implementation is complete
  - required validation has been recorded
  - residual risks are noted
- Update the index so the next ready task is obvious.
- Summarize unfinished items, blockers, and follow-up tasks before ending the turn.

## Operating Rules

- Keep task files concise and decision-oriented. Summarize outputs instead of dumping long command logs.
- Store durable progress in files, not only in transient chat updates.
- Prefer one source of truth for status. The index should summarize; task files should hold the detail.
- Keep all files for a single orchestration run inside its dated run directory. Do not scatter sibling task files directly into the parent tasks root once the run directory exists.
- Treat `Progress Log` as mandatory for long-running work: never let more than 30-60 minutes of active execution pass without a checkpoint entry.
- When a worker or validator agent finishes, merge its result into the task files before moving on.
- Use quality-check subagents proactively when they reduce blind spots: validator for tests/manual verification, reviewer for risk review, blocker investigator for root-cause isolation.
- When subagents are available, treat per-task validator passes as the default close-out path for implementation-heavy child tasks, not an optional extra.
- When delegating, include the `gpt-5.4` + `xhigh` requirement in the prompt or tool arguments so the execution choice is explicit and auditable.
- Do not mark a task `done` without at least one concrete `Verification` entry; if verification is pending, leave the task open and say why.
- By default, continue from planning into execution unless the user explicitly wants planning only.
- When linking files from the index, prefer paths relative to the run directory so the tracker remains easy to move or archive as one unit.

## References

- Read [references/task-file-schema.md](references/task-file-schema.md) when creating or updating task files.
- Read [references/index-file-format.md](references/index-file-format.md) when creating or refreshing the master tracker.
- Read [references/decomposition-rules.md](references/decomposition-rules.md) when deciding task granularity.
- Read [references/status-blocker-policy.md](references/status-blocker-policy.md) when updating progress, blockers, or ownership.
- Read [references/multi-agent-playbook.md](references/multi-agent-playbook.md) when deciding whether to spawn agents or how to divide roles.
- Read [references/verification-log-format.md](references/verification-log-format.md) when logging tests, manual checks, or review results.
- Read [references/examples.md](references/examples.md) when you want a compact example of the file structure.
