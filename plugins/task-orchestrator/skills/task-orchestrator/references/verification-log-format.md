# Verification Log Format

Keep verification entries compact and useful.

## Record

- Type: automated test, manual check, review, or exploratory validation
- Scope: what was verified
- Command or method
- Result: pass, fail, partial, or blocked
- Notes: concise evidence, failure mode, or residual risk

## Example

```md
## Verification
- 2026-03-10 11:20
  - Type: automated test
  - Scope: sync mapping
  - Command: `swift test --filter SyncMappingTests`
  - Result: pass
  - Notes: record mapping for Routine and LockConfig passes

- 2026-03-10 12:05
  - Type: manual check
  - Scope: macOS overlay visibility
  - Method: launch app, trigger local lock state, switch Spaces
  - Result: partial
  - Notes: visible on standard desktop, needs follow-up on fullscreen app
```

## Rules

- Do not paste full logs unless they are short and decisive.
- If verification cannot run, say why.
- If validation is intentionally skipped, state that explicitly.
- Record at least one verification entry before changing a task status to `done`.
- When a `Validator` or `Reviewer` subagent performs the check, note that role in `Notes` or `Method` so the quality gate is traceable.
