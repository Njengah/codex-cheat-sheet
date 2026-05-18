# Codex Refactoring Workflow

Use this when behavior must remain stable.

## Prompt

```text
Refactor [MODULE / FILE / FEATURE] without changing external behavior.

Before editing:
- inspect existing tests
- identify public APIs
- explain the refactor boundary

After editing:
- run relevant tests
- summarize behavior-preserving changes
- call out any risk
```

## Rules

- Preserve public APIs unless explicitly changing them.
- Keep commits small.
- Refactor only one concern at a time.
- Verify with existing tests before adding new behavior.

