# Codex Git And PR Workflow

Use this when preparing work for review.

## Prompt

```text
Prepare this change for a pull request.

Inspect:
- git status
- git diff
- recent commits if relevant

Return:
- concise PR title
- summary
- test evidence
- risks
- reviewer notes
```

## PR Checklist

- Diff is scoped.
- Tests are documented.
- Risks are named.
- README or docs updated if behavior changed.
- No unrelated files included.

