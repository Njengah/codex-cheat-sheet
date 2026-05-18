# Codex CLI And Slash Commands Field Guide

This is a practical command reference for engineers using Codex as a repo-aware coding agent. It focuses on commands that change how you work: session control, repo edits, review, approvals, sandboxing, MCP servers, non-interactive automation, and cloud/background tasks.

The goal is not to list commands mechanically. The goal is to show when a command changes the engineering outcome.

## Mental Model

Codex has three overlapping control surfaces:

| Surface | Use It For | Examples |
| --- | --- | --- |
| Shell commands | Start Codex, run one-shot tasks, review diffs, manage MCP servers, work with cloud tasks | `codex`, `codex exec`, `codex review`, `codex mcp`, `codex cloud` |
| Slash commands | Control an active interactive session without leaving the TUI | `/model`, `/approval`, `/sandbox`, `/review`, `/status`, `/help` |
| Config file | Persist defaults for models, sandboxing, approvals, MCP servers, UI, review model, profiles, and feature flags | `~/.codex/config.toml` |

Use shell commands for repeatability, slash commands for in-session steering, and config for team or personal defaults.

## Shell Command Reference

Captured from `codex.cmd --help` on Windows and cross-checked against OpenAI docs.

| Command | Purpose | Serious Use Case |
| --- | --- | --- |
| `codex` | Start interactive Codex in the current repo | Long-form engineering session, feature work, debugging |
| `codex "prompt"` | Start interactive Codex with an initial prompt | Jump straight into repo analysis or a scoped task |
| `codex exec` / `codex e` | Run Codex non-interactively | CI-style checks, scripted analysis, reproducible one-shot tasks |
| `codex review` | Review code non-interactively | Pre-commit or pre-PR review |
| `codex login` / `codex logout` | Manage authentication | Account setup or shared machine cleanup |
| `codex mcp` | Manage external MCP servers | Add docs, browser, design, database, observability, or internal tool access |
| `codex mcp-server` | Run Codex itself as an MCP server | Expose Codex as a tool to another agent framework |
| `codex app` | Launch the desktop app | Move from terminal to app workflow |
| `codex completion` | Generate shell completion scripts | Team/dev environment setup |
| `codex update` | Update Codex | Keep CLI current |
| `codex sandbox` | Run commands in Codex-provided sandbox | Test shell behavior under sandbox constraints |
| `codex apply` / `codex a` | Apply latest diff from a Codex agent | Bring agent-generated changes into local working tree |
| `codex resume` | Resume a previous interactive session | Continue work without losing context |
| `codex fork` | Fork a previous session | Explore an alternative implementation path |
| `codex cloud` | Browse/apply Codex Cloud tasks | Remote/background coding tasks |
| `codex features` | Inspect feature flags | Debug feature availability |

## High-Value CLI Options

| Option | Values / Shape | Use |
| --- | --- | --- |
| `-m, --model <MODEL>` | model name | Override the model for a session or run |
| `-c, --config <key=value>` | TOML-style override | Override config without editing `config.toml` |
| `-p, --profile <PROFILE>` | config profile | Use a named config profile |
| `-s, --sandbox <MODE>` | `read-only`, `workspace-write`, `danger-full-access` | Control command execution sandbox |
| `-a, --ask-for-approval <POLICY>` | `untrusted`, `on-request`, `never` | Control approval prompts |
| `-C, --cd <DIR>` | path | Set working root |
| `--add-dir <DIR>` | repeatable path | Add writable roots beyond the main workspace |
| `-i, --image <FILE>` | repeatable file | Attach screenshots or diagrams |
| `--search` | boolean flag | Enable live web search for the session |
| `--oss` | boolean flag | Use open-source provider |
| `--local-provider <PROVIDER>` | `lmstudio`, `ollama` | Select local OSS provider |
| `--enable <FEATURE>` | repeatable | Enable feature flag via CLI |
| `--disable <FEATURE>` | repeatable | Disable feature flag via CLI |

### Safe Defaults For Serious Work

```bash
# Explore and plan, no edits expected
codex -s read-only -a on-request "Map this repo and propose a safe implementation plan."

# Normal implementation inside the repo
codex -s workspace-write -a on-request "Implement the approved plan and run verification."

# Non-interactive review of current changes
codex review --uncommitted "Focus on bugs, regressions, security, and missing tests."
```

Avoid `--dangerously-bypass-approvals-and-sandbox` unless you are inside a separate disposable environment. It disables both confirmation prompts and sandboxing.

## Non-Interactive Mode: `codex exec`

Use `codex exec` when you want a repeatable command that can run from scripts, CI experiments, or local automation.

```bash
# One-shot repo analysis
codex exec "Find the build, lint, and test commands for this project."

# Read prompt from stdin
Get-Content .\task.md | codex exec -

# Run in a specific directory
codex exec -C ../my-app "Review the auth module for obvious bugs."

# Emit JSONL events for automation
codex exec --json "Summarize the current architecture."

# Write final response to a file
codex exec -o codex-summary.md "Create a maintenance plan for this repo."
```

### `codex exec` Options Worth Knowing

| Option | Why It Matters |
| --- | --- |
| `--skip-git-repo-check` | Allows Codex outside a Git repo |
| `--ephemeral` | Avoids persisting session files |
| `--ignore-user-config` | Runs without loading `$CODEX_HOME/config.toml` |
| `--ignore-rules` | Ignores user/project execpolicy rules |
| `--output-schema <FILE>` | Forces final response to match a JSON Schema |
| `--json` | Streams events as JSONL |
| `-o, --output-last-message <FILE>` | Saves the final answer for scripts |

## Code Review Commands

Use `codex review` for review-first workflows.

```bash
# Review all current local changes
codex review --uncommitted

# Review current branch against main
codex review --base main

# Review a specific commit
codex review --commit abc123

# Add custom review instructions
codex review --uncommitted "Only report correctness bugs, security issues, and missing tests."
```

Review output should be treated like a senior reviewer’s first pass: useful, but not a substitute for tests.

## Slash Command Reference

Slash commands are the keyboard-first control layer inside interactive Codex. Type `/` in the composer to open the command popup. Treat the popup as the source of truth for your installed version because commands can vary across CLI, IDE, desktop, plugins, and feature flags.

### Core Slash Commands

These are the commands worth teaching first because they change real engineering behavior.

| Slash Command | Purpose | Serious Use Case |
| --- | --- | --- |
| `/help` | Show available commands | Confirm what your installed Codex build supports |
| `/status` | Show current model, approval mode, sandbox mode, active skills, and session state | Debug unexpected agent behavior before a risky edit |
| `/review` | Trigger code review mode | Review the current working tree before commit or PR |
| `/clear` | Clear conversation history | Start a new unrelated task without stale context |
| `/reset` | Full session reset where supported | Recover from a polluted or confused session |
| `/model` | Switch model mid-session | Use a stronger model for architecture/debugging or a faster model for routine work |
| `/approval` | Change approval mode | Move between cautious review and faster implementation |
| `/sandbox` | Change sandbox policy | Move between read-only exploration, workspace edits, and isolated high-trust execution |
| `/use` | Load a skill | Force a specialized workflow instead of relying on automatic skill detection |
| `/apps` | Manage app connectors | Pull app context into the session when connectors are available |

Common aliases documented for fast TUI usage:

| Command | Alias |
| --- | --- |
| `/review` | `/r` |
| `/clear` | `/c` |
| `/help` | `/h` |
| `/status` | `/s` |

### Approval Slash Command

Approval mode controls how much autonomy Codex has.

```text
/approval suggest
/approval auto-edit
/approval full-auto
```

| Mode | Behavior | Use |
| --- | --- | --- |
| `suggest` | Codex asks before file writes and shell commands | Audits, unfamiliar repos, security-sensitive code |
| `auto-edit` | Codex can edit files but asks before shell commands | Normal implementation where you want command control |
| `full-auto` | Codex can edit files and run sandboxed commands | Fast iteration in a safe sandbox or disposable branch |

### Sandbox Slash Command

Sandbox mode controls what Codex-executed commands can access.

```text
/sandbox read-only
/sandbox workspace-write
/sandbox danger-full-access
```

| Mode | Behavior | Use |
| --- | --- | --- |
| `read-only` | Explore and inspect without writes | Planning, code review, architecture mapping |
| `workspace-write` | Write inside the current workspace | Normal feature work and fixes |
| `danger-full-access` | No sandbox restriction | Only inside disposable, externally sandboxed environments |

### Version-Dependent Slash Commands

Newer Codex builds and plugin-enabled environments may expose additional commands such as context compaction, session resume/fork, MCP inspection, plugin browsing, IDE context, hooks, themes, keymaps, and status-line configuration. Do not document them as guaranteed until you confirm them in your installed TUI with:

```text
/help
/status
```

When adding version-specific commands to this repo, capture:

- Codex CLI version from `codex --version`.
- Screenshot or copied `/help` output.
- Whether the command appears in CLI, IDE, desktop app, or plugin context.
- What feature flags or plugins were enabled.

## MCP Servers: Practical Setup

MCP is how Codex gets external tools: docs search, browser inspection, design files, observability logs, internal APIs, and custom workflow tools.

### Add MCP Servers From CLI

```bash
# Add a stdio MCP server
codex mcp add context7 -- npx -y @upstash/context7-mcp

# Add a stdio MCP server with environment variables
codex mcp add my-server --env API_TOKEN=$env:API_TOKEN -- node server.js

# Add a streamable HTTP MCP server
codex mcp add figma --url https://mcp.figma.com/mcp --bearer-token-env-var FIGMA_OAUTH_TOKEN

# List configured MCP servers
codex mcp list

# List configured servers as JSON
codex mcp list --json

# Inspect one server
codex mcp get context7

# Remove a server
codex mcp remove context7

# Authenticate to an OAuth MCP server
codex mcp login figma
```

### MCP Config Examples

Codex stores MCP configuration in `~/.codex/config.toml`.

```toml
[mcp_servers.context7]
command = "npx"
args = ["-y", "@upstash/context7-mcp"]
env_vars = ["LOCAL_TOKEN"]

[mcp_servers.context7.env]
MY_ENV_VAR = "MY_ENV_VALUE"
```

HTTP server with bearer-token environment variable:

```toml
[mcp_servers.figma]
url = "https://mcp.figma.com/mcp"
bearer_token_env_var = "FIGMA_OAUTH_TOKEN"
http_headers = { "X-Figma-Region" = "us-east-1" }
```

Constrain exposed tools and approval behavior:

```toml
[mcp_servers.chrome_devtools]
url = "http://localhost:3000/mcp"
enabled_tools = ["open", "screenshot"]
disabled_tools = ["screenshot"] # applied after enabled_tools
default_tools_approval_mode = "prompt"
startup_timeout_sec = 20
tool_timeout_sec = 45
enabled = true

[mcp_servers.chrome_devtools.tools.open]
approval_mode = "approve"
```

### MCP Design Rules

- Start with read-only tools before write tools.
- Use `enabled_tools` to expose only the tools Codex needs.
- Use `disabled_tools` for risky operations even if they are part of a server.
- Set `default_tools_approval_mode = "prompt"` when a server can mutate external state.
- Keep secrets in environment variables, not committed config.
- Run `/mcp verbose` inside the TUI to confirm loaded servers and tool diagnostics.

## Sandboxing And Approval Policies

Sandboxing controls what shell commands can access. Approval policy controls when Codex asks before actions.

### Sandbox Modes

| Mode | Meaning | Use |
| --- | --- | --- |
| `read-only` | Commands can read, but not write workspace files | Exploration, audit, review |
| `workspace-write` | Commands can write in the workspace and configured writable roots | Normal implementation |
| `danger-full-access` | No sandbox restriction | Disposable containers or trusted isolated environments only |

### Approval Policies

| Policy | Meaning | Use |
| --- | --- | --- |
| `untrusted` | Only trusted commands run without asking | Maximum safety |
| `on-request` | Codex decides when to request approval | Interactive development |
| `never` | Codex never asks; failures return to the model | Non-interactive automation |

OpenAI marks `on-failure` as deprecated. Prefer `on-request` for interactive work and `never` for non-interactive runs.

### Config Example

```toml
model = "gpt-5.2-codex"
approval_policy = "on-request"
sandbox_mode = "workspace-write"

[sandbox_workspace_write]
network_access = false
writable_roots = ["../shared"]
```

## Serious Engineering Workflows

### 1. Read-Only Architecture Pass

```bash
codex -s read-only -a on-request "Map this repo, identify build/test commands, and list risk areas. Do not edit."
```

Inside TUI:

```text
/status
/plan Add OAuth login without changing existing password login.
```

### 2. Implementation With Diff Review

```text
Implement the approved plan. Keep changes scoped. Run relevant tests.
```

Then:

```text
/diff
/review
```

### 3. MCP Docs-Aware Development

Use when current library/API details matter.

```text
/mcp verbose
Use the docs MCP to confirm the current API before editing. Then update the integration and add a regression test.
```

### 4. Non-Interactive CI Experiment

```bash
codex exec --json -s read-only -a never "Review this repo for likely missing test coverage. Return top 10 risks."
```

### 5. Cloud Task Flow

```bash
# Submit / browse cloud tasks depending on your setup
codex cloud list
codex cloud status <task-id>
codex cloud diff <task-id>
codex cloud apply <task-id>
```

Use cloud/background tasks for isolated work: test generation, doc drafts, small bug fixes, or narrow refactors.

## Sources

- [OpenAI Codex CLI slash commands](https://developers.openai.com/codex/cli/slash-commands)
- [OpenAI Codex configuration reference](https://developers.openai.com/codex/config-reference)
- [OpenAI Codex MCP documentation](https://developers.openai.com/codex/mcp)
- [OpenAI Codex CLI getting started](https://help.openai.com/en/articles/11096431)
- Local command output from `codex.cmd --help`, `codex.cmd exec --help`, `codex.cmd review --help`, and `codex.cmd mcp --help`
