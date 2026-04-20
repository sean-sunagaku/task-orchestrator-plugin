# Task File Schema

Use this schema for each child task file.

## Required Sections

- `Status`
- `Goal`
- `Parent / Depends On`
- `Done When`
- `Checklist`
- `Progress Log`
- `Blockers`
- `Verification`
- `Decision Log`
- `Next Action`

## Minimal Template

```md
# TASK-XX: Title

## Status
- Status: todo
- Owner: main / agent-name
- Last Updated: YYYY-MM-DD HH:mm

## Goal
- What this task should accomplish

## Parent / Depends On
- Parent task or index entry
- Dependencies

## Done When
- Concrete completion condition 1
- Concrete completion condition 2

## Checklist
- [ ] Step 1
- [ ] Step 2

## Progress Log
- YYYY-MM-DD HH:mm: Created task

## Blockers
- None

## Verification
- Pending

## Decision Log
- YYYY-MM-DD HH:mm: Initial assumption

## Next Action
- First next step
```

## Notes

- Keep `Progress Log` concise. Record decisions and state changes, not every keystroke.
- For long-running tasks, add a checkpoint entry at every meaningful milestone and at least every 30-60 minutes while work is active.
- Keep `Verification` separate from `Progress Log` so readiness is easy to audit.
- Do not mark a task `done` unless `Verification` contains at least one concrete entry or an explicit reason it cannot run yet.
- Update `Last Updated` whenever status, blockers, or verification changes materially.
