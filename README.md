<h1 align="center">OpenAI Codex Cheat Sheet</h1>

<p align="center">
  <strong>A field guide for serious AI engineering with Codex CLI, repo workflows, testing, review, MCP, and agentic automation.</strong>
</p>

<p align="center">
  <a href="https://github.com/openai/codex"><img src="https://img.shields.io/badge/OpenAI-Codex-111827?style=for-the-badge&logo=openai&logoColor=white" alt="OpenAI Codex"></a>
  <a href="https://developers.openai.com/codex"><img src="https://img.shields.io/badge/Docs-Codex-2563EB?style=for-the-badge&logo=readthedocs&logoColor=white" alt="Codex Docs"></a>
  <a href="https://github.com/Njengah/claude-code-cheat-sheet"><img src="https://img.shields.io/badge/Companion-Claude%20Code%20Cheat%20Sheet-D97757?style=for-the-badge&logo=anthropic&logoColor=white" alt="Claude Code Cheat Sheet"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-16A34A?style=for-the-badge" alt="MIT License"></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Focus-CLI%20Workflows-0F172A?style=flat-square" alt="CLI Workflows">
  <img src="https://img.shields.io/badge/Focus-MCP%20Servers-7C3AED?style=flat-square" alt="MCP Servers">
  <img src="https://img.shields.io/badge/Focus-Code%20Review-DC2626?style=flat-square" alt="Code Review">
  <img src="https://img.shields.io/badge/Focus-Testing-059669?style=flat-square" alt="Testing">
  <img src="https://img.shields.io/badge/Focus-Agentic%20Coding-EA580C?style=flat-square" alt="Agentic Coding">
</p>

---

## What This Is

This is a practical Codex engineering reference for developers who want to use Codex as more than a prompt box.

It is designed for real repo work:

- reading unfamiliar codebases
- planning changes before editing
- making scoped patches
- running verification commands
- reviewing diffs before PRs
- building repeatable prompt and workflow systems
- connecting Codex to external tools through MCP
- turning AI-assisted development into a disciplined engineering loop

This repo follows the same public-learning standard as my [Claude Code Cheat Sheet](https://github.com/Njengah/claude-code-cheat-sheet), but the focus is different:

```text
Claude Code Cheat Sheet -> mastering Claude Code commands, agents, and workflows
Codex Cheat Sheet       -> mastering Codex for repo-based AI engineering
```

## Quick Start

```bash
# Install Codex CLI
npm install -g @openai/codex

# Start Codex from a project root
codex

# Start with an initial prompt
codex "Map this repo and identify the build, lint, and test commands."

# Check installed version
codex --version

# Update Codex CLI
npm i -g @openai/codex@latest
```

Codex CLI is available on macOS, Windows, and Linux. On Windows, you can run it natively in PowerShell with the Windows sandbox, or use WSL2 when you need a Linux-native environment.

## Engineering Loop

The serious Codex workflow is not "ask AI to code." It is:

```text
Inspect -> Plan -> Patch -> Verify -> Review -> Document
```

| Stage | Codex Job | Evidence |
| --- | --- | --- |
| Inspect | Read repo structure, tests, configs, and conventions | File map, commands, risk areas |
| Plan | Propose a scoped path before editing | Short implementation plan |
| Patch | Make the smallest safe change | Focused diff |
| Verify | Run tests, build, type checks, or manual checks | Fresh command output |
| Review | Inspect the diff like a PR reviewer | Findings or explicit no-findings result |
| Document | Capture workflow, prompts, results, and lessons | README, notes, reusable prompt |

## The Cheat Sheet Map

| Area | What You Learn | Repo Section |
| --- | --- | --- |
| CLI basics | Install, launch, update, start with prompts | This README |
| Repo navigation | How to make Codex map unfamiliar systems | Level 2 |
| Safe editing | How to scope changes and avoid random rewrites | Level 3 |
| Verification | How to force tests and proof before claims | Level 4 |
| Review | How to use Codex as a PR reviewer | Level 5 |
| Agentic workflows | Plan/implement/verify loops for real work | Level 6 |
| MCP integrations | How Codex connects to external tools | Level 7 |
| Workflow recipes | Reusable procedures for common engineering tasks | [`workflows/`](workflows/) |
| Prompt templates | Copy-paste prompts for serious workflows | [`prompts/`](prompts/) |
| Examples | Starter examples for turning tutorials into repos | [`examples/`](examples/) |
| Command reference | CLI commands, slash commands, MCP setup, sandboxing, approvals | [CLI And Slash Commands Field Guide](commands/cli-and-slash-commands.md) |

## Level 1: Setup And First Run

Start Codex inside a Git repository:

```bash
cd your-project
codex
```

Good first prompts:

```text
Explain this repository structure. Identify the main entry points, test setup, build commands, and risky areas.
```

```text
Read the README, package files, config files, and tests. Tell me the safest way to verify this project.
```

```text
Before editing, inspect the code related to [feature] and explain the implementation boundary.
```

## Level 2: Repo Navigation

Use Codex as a codebase map before asking it to write code.

```text
Map this repo by feature area. Include important files, test files, config files, and build commands.
```

```text
Trace the request flow from the frontend UI to the API handler and data layer.
```

```text
Find where authentication is implemented. Explain the data flow, trust boundaries, and security assumptions.
```

### Navigation Checklist

| Goal | Prompt |
| --- | --- |
| Understand architecture | `Explain the architecture and main module boundaries.` |
| Find feature code | `Find the files responsible for [feature] and summarize how they work.` |
| Find tests | `Find tests related to [feature] and tell me what they cover.` |
| Find commands | `Inspect project config and tell me the correct build, lint, and test commands.` |
| Identify risk | `List risky areas before editing and explain why they are risky.` |

## Level 3: Editing And Refactoring

Codex works best when the task is scoped, constrained, and verifiable.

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

- Name the target behavior.
- Name files or modules when possible.
- Tell Codex what must not change.
- Ask it to inspect similar code first.
- Require verification after edits.
- Ask for changed files and evidence in the final summary.

## Level 4: Testing And Verification

Do not let Codex claim success without proof.

```text
Before changing code, identify the command that proves this bug exists. Then fix it and rerun the command.
```

```text
Add focused tests for [behavior]. Run only the relevant test file first, then broader verification if it passes.
```

```text
Run the build and type checks. If anything fails, identify whether the failure is caused by this change or pre-existing.
```

### Verification Table

| Claim | Evidence To Require |
| --- | --- |
| Bug fixed | Failing test before, passing test after |
| Feature implemented | Tests, build, and usage notes |
| Refactor safe | Existing tests still pass |
| Type issue fixed | Type checker output |
| UI change works | Browser check or screenshot |
| API change works | Request/response example or integration test |

## Level 5: Git, PR, And Review Workflows

Use Codex to inspect diffs before you ship.

```text
Review the current git diff for bugs, regressions, missing tests, and unclear code. Prioritize findings by severity.
```

```text
Write a concise PR description from the current diff. Include summary, test evidence, and risks.
```

```text
Inspect the last commit and tell me what changed, why it matters, and what should be tested.
```

### Review Standard

```text
Act as a senior reviewer. Focus only on bugs, security issues, regressions, missing tests, and maintainability risks.
```

Good Codex reviews should include:

- severity
- file reference
- exact risk
- concrete fix
- test gap

## Level 6: Agentic Engineering Patterns

Use Codex as an engineering agent with explicit stages.

### Plan -> Implement -> Verify

```text
Create a short implementation plan. Do not edit files yet.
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

MCP is how Codex becomes more than a local repo agent. Use MCP for external tools and current context.

High-value MCP categories:

| MCP Category | Use Case |
| --- | --- |
| Docs MCP | Verify current API behavior before editing |
| Browser MCP | Inspect local UIs, screenshots, and frontend behavior |
| Database MCP | Understand schemas and query behavior |
| GitHub MCP | Work with issues, PRs, and repo metadata |
| Design MCP | Pull design context into implementation |
| Content MCP | Connect articles, newsletters, publishing, and docs workflows |

Example config placeholder:

```toml
# ~/.codex/config.toml
# Keep real secrets out of committed files.
```

## Level 8: Cloud Delegation And Background Work

Use cloud/background tasks for isolated work:

- focused bug fixes
- test generation for a known module
- documentation drafts from code
- narrow refactors
- flaky test investigation

Avoid delegating:

- vague product direction
- ambiguous rewrites
- security-sensitive changes without review
- large migrations without tests

## Workflow Recipes

Detailed recipes live in [`workflows/`](workflows/):

| Workflow | Purpose |
| --- | --- |
| [Planning](workflows/planning.md) | Turn broad tasks into scoped implementation plans |
| [Debugging](workflows/debugging.md) | Reproduce, diagnose, patch, and prove fixes |
| [Refactoring](workflows/refactoring.md) | Improve structure without changing behavior |
| [Testing](workflows/testing.md) | Add focused tests and verification evidence |
| [Code Review](workflows/code-review.md) | Review diffs like a senior engineer |
| [Git And PR](workflows/git-pr-workflow.md) | Prepare changes for review |

## Technical References

- [Codex CLI And Slash Commands Field Guide](commands/cli-and-slash-commands.md)

## Prompt Templates

Reusable prompts live in [`prompts/`](prompts/):

| Prompt | Use |
| --- | --- |
| [Architect](prompts/architect.md) | Planning, architecture, risk analysis |
| [Executor](prompts/executor.md) | Scoped implementation |
| [Reviewer](prompts/reviewer.md) | Diff review and quality gate |
| [Bug Fix](prompts/bug-fix.md) | Reproduction-first debugging |
| [Test Generation](prompts/test-generation.md) | Focused test coverage |

## Examples

Example workflows live in [`examples/`](examples/):

| Example | Focus |
| --- | --- |
| [Bug Fix Workflow](examples/bug-fix-workflow/README.md) | Debugging with evidence |
| [Refactor Workflow](examples/refactor-workflow/README.md) | Behavior-preserving changes |
| [Test Generation Workflow](examples/test-generation-workflow/README.md) | Adding meaningful tests |
| [AI Agent Project Workflow](examples/ai-agent-project-workflow/README.md) | Building small AI agent projects |

## Best Practices

### Beginner

- Start from a clean branch.
- Ask Codex to inspect before editing.
- Keep prompts concrete.
- Run verification commands yourself when environment details matter.

### Intermediate

- Use Codex for diff review before commits.
- Ask for risk analysis before refactors.
- Turn repeated workflows into reusable prompts.
- Keep acceptance criteria in the prompt.

### Advanced

- Create repo-specific instructions.
- Use MCP for external context.
- Use test-first workflows.
- Delegate isolated work to background agents.
- Build benchmark tasks for model and tool comparisons.

## Troubleshooting

| Problem | Fix |
| --- | --- |
| Codex edits too much | Narrow the prompt, name files, and ask for the smallest safe change |
| Codex misses conventions | Ask it to inspect similar files before editing |
| Tests fail for unrelated reasons | Ask Codex to separate pre-existing failures from change-caused failures |
| Output is vague | Ask for file references, commands run, and exact evidence |
| Workflow gets too long | Ask Codex to summarize state and continue from a checklist |

## Resources

- [OpenAI Codex Documentation](https://developers.openai.com/codex)
- [OpenAI Codex CLI Getting Started](https://help.openai.com/en/articles/11096431)
- [OpenAI Codex Cloud Overview](https://platform.openai.com/docs/codex/overview)
- [OpenAI Code Generation Guide](https://platform.openai.com/docs/guides/code-generation)
- [OpenAI Docs MCP](https://platform.openai.com/docs/docs-mcp)
- [OpenAI Codex GitHub Repository](https://github.com/openai/codex)

## License

MIT License.

## Support

If this repo helps you use Codex for serious engineering work, star it and share it with developers learning AI engineering.
