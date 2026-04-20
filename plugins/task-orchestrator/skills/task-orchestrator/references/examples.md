# Examples

## Example Index

```md
# docs/tasks/2026-03-10-login-sync-foundation/INDEX.md

# Master Tracker

## Execution Order
- [ ] TASK-01 Discovery spike
- [ ] TASK-02 Shared foundation
- [ ] TASK-03 iOS flow

## Tracker
| ID | Title | Status | Owner | Depends On | File | Notes |
|---|---|---|---|---|---|---|
| TASK-01 | Discovery spike | doing | main | - | ./TASK-01.md | Login Item decision |
| TASK-02 | Shared foundation | todo | - | TASK-01 | ./TASK-02.md | |
| TASK-03 | iOS flow | todo | - | TASK-02 | ./TASK-03.md | |
```

## Example Child Task

```md
# TASK-01: Discovery spike

## Status
- Status: doing
- Owner: main
- Last Updated: 2026-03-10 11:30

## Goal
- Confirm the startup and sync strategy before implementation

## Parent / Depends On
- Parent: Master Tracker
- Depends On: -

## Done When
- Startup method is chosen
- Sync strategy has primary and fallback options

## Checklist
- [x] Compare Login Item vs LaunchAgent
- [ ] Confirm CloudKit sync approach
- [ ] Write the decision summary

## Progress Log
- 2026-03-10 10:55: Created task
- 2026-03-10 11:20: Chose Login Item as primary direction

## Blockers
- None

## Verification
- Pending

## Decision Log
- 2026-03-10 11:20: Prefer Login Item for App Store alignment

## Next Action
- Confirm CloudKit strategy
```
