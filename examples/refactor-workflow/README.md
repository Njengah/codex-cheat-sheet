# Refactor Workflow Example

## Scenario

You want to clean up code without changing behavior.

## Codex Prompt

```text
Refactor this module without changing behavior:

[MODULE]

Inspect tests first, preserve public APIs, keep the diff scoped, and run verification.
```

## Evidence To Capture

- Existing tests before refactor.
- Before/after structure.
- Passing tests after refactor.
- Any remaining risks.

