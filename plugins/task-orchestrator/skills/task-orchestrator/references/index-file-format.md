# Index File Format

Use one index file as the top-level tracker.

## Purpose

- Show the full task graph at a glance
- Make ready work obvious
- Surface blockers and dependencies
- Give child task files one parent source of truth

## Recommended Sections

- `Status Summary`
- `Execution Order`
- `Tracker`
- `Active Blockers`
- `Ready Queue`
- `Done Log`

## Recommended Tracker Table

```md
| ID | Title | Status | Owner | Depends On | File | Notes |
|---|---|---|---|---|---|---|
| TASK-01 | Discovery spike | doing | main | - | docs/todo/TASK-01.md | Lock strategy |
| TASK-02 | Shared sync layer | todo | - | TASK-01 | docs/todo/TASK-02.md | |
```

## Update Rules

- Update the index before or immediately after changing task status.
- Reflect new child tasks in the index as soon as they are created.
- Keep `Ready Queue` limited to tasks that are actually unblocked.
- Add short notes instead of duplicating the entire task contents.
