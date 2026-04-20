# Decomposition Rules

Use these rules to decide whether a task should remain whole or be split.

## Split a Task When

- It spans multiple subsystems or repos
- It combines research, implementation, and validation in a way that obscures progress
- It can become blocked independently of sibling work
- It is large enough that one status label is no longer informative
- A separate validator or reviewer could work in parallel

## Do Not Split a Task When

- The work is a short, linear change
- The child tasks would only produce bookkeeping overhead
- The work shares the same file set and cannot be safely parallelized
- The validation is trivial and does not justify a separate unit

## Good Child Task Properties

- Has a clear completion condition
- Has a clear dependency set
- Has a clear owner
- Can be marked `done`, `blocked`, or `dropped` independently

## Size Heuristics

- Prefer tasks that can usually finish within one focused work session or one day
- If the checklist exceeds about 8 to 12 meaningful items, consider splitting
- If a single checklist item is itself multi-step and risky, split it into its own file
