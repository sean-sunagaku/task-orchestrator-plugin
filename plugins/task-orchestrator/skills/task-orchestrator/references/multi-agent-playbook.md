# Multi-Agent Playbook

Default to single-agent execution. Use multi-agent only when it shortens the critical path or improves confidence without creating merge risk.

When this skill delegates, use `model: gpt-5.4` and `reasoning_effort: xhigh` for every subagent unless the user explicitly asks for a different model or effort level.

## Good Times to Use Multi-Agent

- A parent task can be split into independent child tasks
- Implementation can proceed while validation or review runs in parallel
- A blocker can be investigated off the main path
- You need a challenger or reviewer to catch hidden risks before closing a task
- You want a dedicated quality gate via `Validator` or `Reviewer` after an implementation checkpoint

## Avoid Multi-Agent When

- The next local step is blocked on the delegated result
- Multiple workers would edit the same files
- The task is too small to justify coordination overhead
- The work is exploratory and not yet decomposed

## Recommended Roles

- `Decomposer`
  - Break a parent task into child task files and exit criteria
- `Worker`
  - Implement one bounded task with a clear write scope
- `Validator`
  - Run tests, manual checks, or reproducibility checks
- `Reviewer`
  - Review diffs for risk, regressions, and missing cases
- `Blocker Investigator`
  - Isolate root causes, dependency issues, or environment constraints

## Coordination Rules

- Assign one clear owner per task file.
- Do not assign the same writable scope to multiple workers.
- Update the task file when spawning an agent and when integrating the result.
- For long-running work, record a checkpoint in `Progress Log` before delegation, after each meaningful milestone, and at least every 30-60 minutes while work is active.
- Wait sparingly. Keep doing non-overlapping work locally whenever possible.
- If a validator finds a failure, keep the task open and record the failure in `Verification`.
- Prefer `Validator` and `Reviewer` subagents as read-only quality gates. If they need to patch code, give them a bounded write scope that does not overlap with active workers.
- Record the chosen subagent model and reasoning level in the task file when it matters for traceability.

## Prompt Shape

Use short prompts that specify:

- exact task goal
- write scope
- what to avoid touching
- expected output
- what should be written back into the task file after return
- whether the agent is acting as a read-only quality gate or has explicit permission to patch
- required execution settings: `model: gpt-5.4`, `reasoning_effort: xhigh` unless the user has overridden them
