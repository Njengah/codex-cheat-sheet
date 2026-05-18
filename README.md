# OpenAI Codex Cheat Sheet

> A practical, field-tested guide to using OpenAI Codex for AI engineering, agentic coding, repo navigation, debugging, refactoring, testing, Git workflows, and automation.

This repo follows the same standard as my [Claude Code Cheat Sheet](https://github.com/Njengah/claude-code-cheat-sheet), but the focus is different:

```text
Claude Code Cheat Sheet -> master Claude Code commands and workflows
Codex Cheat Sheet       -> master repo-based AI engineering with Codex
```

Codex is not just a code generator. It is a coding agent that can help you understand codebases, make edits, run verification commands, review diffs, and delegate engineering tasks across local and cloud workflows.

---

## Quick Start

```bash
# Install Codex CLI
npm install -g @openai/codex

# Start Codex from a project root
codex

# Check installed version
codex --version

# Update Codex CLI
npm i -g @openai/codex@latest
```

Codex CLI is available on macOS, Windows, and Linux. On Windows, you can run it natively in PowerShell with the Windows sandbox, or use WSL2 when you need a Linux-native environment.

## Table Of Contents

- [CLI And Slash Commands Field Guide](commands/cli-and-slash-commands.md)
- Level 1: Setup And First Run
- Level 2: Repo Navigation
- Level 3: Editing And Refactoring
- Level 4: Testing And Verification
- Level 5: Git, PR, And Review Workflows
- Level 6: Agentic Engineering Patterns
- Level 7: MCP, Tools, And Integrations
- Level 8: Cloud Delegation And Background Work
- Workflow Recipes
- Prompt Templates
- Troubleshooting
- Resources

## Level 1: Setup And First Run

### Install

```bash
npm install -g @openai/codex
```

### Start In A Repo

```bash
cd your-project
codex
```

Good first prompts:

```text
Explain this repository structure and identify the main entry points.
```

```text
Read the README, package files, and test setup. Tell me how to run and verify this project.
```

```text
Find the highest-risk parts of this codebase before I start editing.
```

## Level 2: Repo Navigation

Use Codex as a codebase map before asking it to make changes.

```text
Map this repo by feature area. Include important files, test files, config files, and build commands.
```

```text
Trace the request flow from the frontend UI to the API handler and database layer.
```

```text
Find where authentication is implemented. Explain the data flow and security assumptions.
```

### Navigation Checklist

| Goal | Prompt |
| --- | --- |
| Understand architecture | `Explain the architecture and main module boundaries.` |
| Find feature code | `Find the files responsible for [feature] and summarize how they work.` |
| Find tests | `Find tests related to [feature] and tell me what they cover.` |
| Find build commands | `Inspect project config and tell me the correct build, lint, and test commands.` |
| Identify risks | `List risky areas before editing and explain why they are risky.` |

## Level 3: Editing And Refactoring

Codex works best when the task is scoped and verifiable.

```text
Implement [feature] in the smallest safe change. Follow existing patterns. After editing, run the relevant tests and summarize the diff.
```

```text
Refactor [module] to reduce duplication without changing behavior. Keep public APIs stable and run existing tests.
```

```text
Add error handling for [case]. Include tests that prove the failure path now behaves correctly.
```

### Editing Rules

- Give Codex a clear target.
- Tell it what behavior must not change.
- Ask it to inspect local patterns first.
- Require verification commands after edits.
- Ask for file references in the final summary.

## Level 4: Testing And Verification

The strongest Codex workflows are verification-driven.

```text
Before changing code, identify the command that proves this bug exists. Then fix it and rerun the command.
```

```text
Add focused tests for [behavior]. Run only the relevant test file first, then the full test suite if the focused test passes.
```

```text
Run the build and type checks. If anything fails, identify whether the failure is caused by this change or pre-existing.
```

### Verification Table

| Claim | Evidence To Ask For |
| --- | --- |
| Bug fixed | Failing test before, passing test after |
| Feature implemented | Tests, build, and manual usage notes |
| Refactor safe | Existing tests still pass |
| Type issue fixed | Type checker output |
| UI change works | Screenshot or browser verification |
| API change works | Request/response example or integration test |

## Level 5: Git, PR, And Review Workflows

Codex should help you understand diffs before you ship.

```text
Review the current git diff for bugs, regressions, missing tests, and unclear code. Prioritize findings by severity.
```

```text
Write a concise PR description from the current diff. Include summary, test evidence, and risks.
```

```text
Inspect the last commit and tell me what changed, why it matters, and what should be tested.
```

### Review Prompts

```text
Act as a senior reviewer. Focus only on bugs, security issues, regressions, missing tests, and maintainability risks.
```

```text
Check whether this diff matches the requested behavior. If not, list exact mismatches with file references.
```

## Level 6: Agentic Engineering Patterns

Use Codex as an engineering partner, not a magic autocomplete.

### Plan -> Implement -> Verify

```text
Create a short implementation plan. Wait for confirmation before editing.
```

```text
Implement the approved plan. Keep the change scoped and run verification.
```

```text
Review your own diff as if you were blocking a PR.
```

### Explore -> Patch -> Prove

```text
Explore the code related to [problem]. Do not edit yet. Return files, flows, and suspected root cause.
```

```text
Patch the smallest part of the system that fixes the root cause.
```

```text
Prove the fix with the most relevant test or command.
```

## Level 7: MCP, Tools, And Integrations

Codex can be extended through tooling and MCP-style integrations. Use this for docs, browser workflows, databases, internal APIs, and local automation.

High-value MCP ideas for Codex:

- Official docs lookup for current API behavior.
- Browser testing and screenshots for frontend work.
- Database inspection for schema-aware changes.
- GitHub issue and PR workflows.
- Content publishing workflows for articles, newsletters, and documentation.

Example config concept:

```toml
# ~/.codex/config.toml
# Keep real secrets out of the repo.
```

See official OpenAI docs for current MCP configuration details.

## Level 8: Cloud Delegation And Background Work

Codex can be useful locally and as a cloud/background coding agent. Use cloud-style delegation for tasks that can run independently:

- Fix a well-scoped bug.
- Add tests for a known module.
- Draft documentation from code.
- Refactor isolated files.
- Investigate a flaky test.

Bad delegation tasks:

- Vague product strategy.
- Ambiguous rewrites without acceptance criteria.
- Security-sensitive changes without review.
- Large migrations with no test suite.

## Workflow Recipes

Detailed recipes live in [`workflows/`](workflows/):

- [Planning Workflow](workflows/planning.md)
- [Debugging Workflow](workflows/debugging.md)
- [Refactoring Workflow](workflows/refactoring.md)
- [Testing Workflow](workflows/testing.md)
- [Code Review Workflow](workflows/code-review.md)
- [Git And PR Workflow](workflows/git-pr-workflow.md)

## Technical References

- [Codex CLI And Slash Commands Field Guide](commands/cli-and-slash-commands.md)

## Prompt Templates

Reusable prompts live in [`prompts/`](prompts/):

- [Architect Prompt](prompts/architect.md)
- [Executor Prompt](prompts/executor.md)
- [Reviewer Prompt](prompts/reviewer.md)
- [Bug Fix Prompt](prompts/bug-fix.md)
- [Test Generation Prompt](prompts/test-generation.md)

## Examples

Example project workflows live in [`examples/`](examples/):

- [Bug Fix Workflow](examples/bug-fix-workflow/README.md)
- [Refactor Workflow](examples/refactor-workflow/README.md)
- [Test Generation Workflow](examples/test-generation-workflow/README.md)
- [AI Agent Project Workflow](examples/ai-agent-project-workflow/README.md)

## Best Practices

### Beginner

- Start from a clean git branch.
- Ask Codex to inspect before editing.
- Keep prompts concrete.
- Run the suggested tests yourself if the environment matters.

### Intermediate

- Use Codex for diff review before commits.
- Ask for risk analysis before refactors.
- Turn repeated workflows into reusable prompts.
- Keep acceptance criteria in the prompt.

### Advanced

- Build repo-specific instructions.
- Use MCP for docs and external systems.
- Use Codex for test-first workflows.
- Delegate isolated work to cloud/background tasks.
- Build benchmark tasks for model and tool comparisons.

## Troubleshooting

| Problem | Fix |
| --- | --- |
| Codex edits too much | Narrow the prompt, name specific files, and ask for smallest safe change |
| Codex misses project conventions | Ask it to inspect similar files before editing |
| Tests fail for unrelated reasons | Ask Codex to separate pre-existing failures from change-caused failures |
| Output is too vague | Ask for file references, commands run, and exact evidence |
| Workflow gets too long | Ask Codex to summarize state and continue from a clean checklist |

## Resources

- [OpenAI Codex CLI Getting Started](https://help.openai.com/en/articles/11096431)
- [OpenAI Codex Cloud Overview](https://platform.openai.com/docs/codex/overview)
- [OpenAI Code Generation Guide](https://platform.openai.com/docs/guides/code-generation)
- [OpenAI Docs MCP](https://platform.openai.com/docs/docs-mcp)
- [OpenAI Codex GitHub Repository](https://github.com/openai/codex)

## License

MIT License.

## Support

If this helped you understand Codex workflows, star the repo and share it with developers learning AI engineering.
