# Codex Planning Workflow

Use this when the task is broad, risky, or touches several files.

## Prompt

```text
Study this repository and create a concise implementation plan for:

[TASK]

Do not edit files yet.

Return:
- relevant files
- current behavior
- proposed changes
- risks
- verification commands
- open questions only if they block implementation
```

## Good For

- New features.
- Multi-file changes.
- Refactors.
- Unknown codebases.
- High-risk edits.

## Success Criteria

- The plan names concrete files.
- The plan includes verification commands.
- The plan separates assumptions from known facts.
- The plan is short enough to execute.

