# Codex Code Review Workflow

Use this before committing or opening a PR.

## Prompt

```text
Review the current git diff as a senior engineer.

Prioritize:
- bugs
- regressions
- security issues
- missing tests
- unclear behavior
- maintainability risks

For each finding, include file references, severity, and a concrete fix.
If there are no findings, say that clearly and list remaining test gaps.
```

## Review Standard

Findings first. Summary second. No vague approval without evidence.

