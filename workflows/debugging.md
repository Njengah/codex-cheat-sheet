# Codex Debugging Workflow

Use this when something is broken and you need root cause, not random patches.

## Prompt

```text
Debug this issue:

[BUG / ERROR / STACK TRACE]

First identify the smallest command or test that reproduces the issue.
Then inspect the related code.
Do not edit until you can explain the likely root cause.
After fixing, rerun the reproduction command and summarize the evidence.
```

## Debugging Checklist

- Capture the exact error.
- Find the reproduction path.
- Identify the owner module.
- Patch the root cause.
- Add or update a regression test.
- Rerun verification.

