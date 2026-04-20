# Status and Blocker Policy

## Status Values

- `todo`: Not started
- `doing`: In progress
- `blocked`: Cannot make meaningful progress without resolving a dependency or issue
- `done`: Completed and verified to the expected level
- `dropped`: Explicitly removed from scope

## What to Record

- Owner
- Last updated timestamp
- Blocker description
- Impact
- Unblocking condition
- Next action

## Blocker Rules

- Mark `blocked` as soon as the blocker materially stops progress.
- Record the blocker cause and the smallest next action that could remove it.
- If the blocker affects sibling tasks, reflect that in the index notes.
- If the blocker needs investigation, create a separate child task or assign a blocker-investigator agent.

## Ownership Rules

- Use `main` when the primary agent owns the task.
- Use an agent nickname or role when a sub-agent owns active execution or validation.
- Reassign ownership when the work changes hands, and log the reason briefly in `Progress Log`.
