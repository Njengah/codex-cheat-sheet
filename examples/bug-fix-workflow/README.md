# Bug Fix Workflow Example

Use this example when turning a Medium tutorial or newsletter issue into a reproducible Codex project.

## Scenario

A test is failing or a user reports a bug.

## Codex Prompt

```text
Debug this issue and prove the fix:

[PASTE ERROR]

Find the reproduction command, explain root cause, patch the smallest safe change, and rerun verification.
```

## Evidence To Capture

- Failing command before fix.
- Changed files.
- Passing command after fix.
- Short root-cause explanation.

