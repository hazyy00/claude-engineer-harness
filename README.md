# Agent Harness

An autonomous AI software engineer built on the [Claude Agent SDK](https://github.com/anthropics/claude-agent-sdk-python). Give it a feature request and it manages the full development lifecycle on its own -- from planning and coding to testing, committing, and notifying your team.

Based on [coleam00/your-claude-engineer](https://github.com/coleam00/your-claude-engineer).

> **Note:** This does not work on Windows due to limitations with the Claude Agent SDK and subagents. Use WSL or a Linux VM if you are on Windows.

---

## Key Features

- **Long-Running Autonomy** -- harness architecture enables extended coding sessions across multiple iterations without hitting context limits
- **Multi-Agent Orchestration** -- specialized agents handle distinct concerns (project management, coding, version control, communication)
- **Linear Integration** -- automatic issue tracking with real-time status updates and session handoff
- **GitHub Integration** -- automatic commits, branches, and PR creation
- **Slack Notifications** -- progress updates delivered to your team
- **Arcade MCP Gateway** -- single authentication flow for all external services (Linear, GitHub, Slack)
- **Browser Testing** -- Playwright MCP for automated UI verification
- **Model Configuration** -- per-agent model selection (Haiku, Sonnet, or Opus)

---

## What It Does

Given a project description, the agent:

- Breaks the work into tracked issues in **Linear**
- Writes, tests, and iterates on code, verifying UI changes with **Playwright**
- Commits code, creates branches, and opens **pull requests on GitHub**
- Posts progress updates to your team via **Slack**

The first run takes 10-20 minutes as it sets up the project and creates Linear issues. After that, each session picks up where it left off.

---

## How It Works

### Multi-Agent Orchestration

```
┌───────────────────────────────────────────────────────────────┐
│                   MULTI-AGENT ARCHITECTURE                    │
├───────────────────────────────────────────────────────────────┤
│                                                               │
│                    ┌─────────────────┐                        │
│                    │  ORCHESTRATOR   │  (Haiku by default)    │
│                    │   Coordinates   │                        │
│                    └────────┬────────┘                        │
│                             │                                 │
│           ┌─────────────────┼─────────────────┐               │
│           │                 │                 │               │
│      ┌────▼─────┐    ┌─────▼──────┐   ┌─────▼──────┐          │
│      │  LINEAR  │    │   CODING   │   │   GITHUB   │          │
│      │  (Haiku) │    │  (Sonnet)  │   │  (Haiku)   │          │
│      └──────────┘    └────────────┘   └────────────┘          │
│           │                │                 │                │
│      ┌────▼─────┐          │                 │                │
│      │  SLACK   │          │                 │                │
│      │ (Haiku)  │          │                 │                │
│      └──────────┘          │                 │                │
│                            │                 │                │
│     ┌──────────────────────▼─────────────────▼──────┐         │
│     │         PROJECT OUTPUT (Isolated Git)         │         │
│     │      GENERATIONS_BASE_PATH/project-name/      │         │
│     └───────────────────────────────────────────────┘         │
└───────────────────────────────────────────────────────────────┘
```

Each agent runs in its own context with a scoped set of tools, which prevents context window exhaustion and allows long autonomous sessions. All external services connect through the **Arcade MCP Gateway**, which handles OAuth in a single flow.

### Agent Responsibilities

1. **Orchestrator Agent** -- reads project state from `.linear_project.json`, queries Linear for current status, decides what to work on next, and delegates to specialized agents via the Task tool.

2. **Linear Agent** -- creates and updates Linear projects and issues, manages status transitions (Todo → In Progress → Done), adds implementation comments, and maintains a META issue for session tracking.

3. **Coding Agent** -- implements features based on Linear issues, writes and tests application code, and uses Playwright for browser-based UI testing and validation.

4. **GitHub Agent** *(optional)* -- commits code changes, creates branches, pushes to remote, and opens pull requests. Requires `GITHUB_REPO` in `.env`.

5. **Slack Agent** *(optional)* -- posts progress updates to a Slack channel on feature completion. Requires an existing channel (cannot create channels).

---

## Command Line Options

| Option | Description | Default |
|---|---|---|
| `--project-dir` | Project name or path (relative paths go in generations base) | `./autonomous_demo_project` |
| `--generations-base` | Base directory for all generated projects | `./generations` or `GENERATIONS_BASE_PATH` |
| `--max-iterations` | Max agent iterations | Unlimited |
| `--model` | Orchestrator model: haiku, sonnet, or opus | `haiku` or `ORCHESTRATOR_MODEL` |

---

## Tech Stack

- [Claude Agent SDK](https://github.com/anthropics/claude-agent-sdk-python)
- [Arcade AI](https://arcade.dev) -- OAuth gateway for Linear, GitHub, and Slack
- [@playwright/mcp](https://github.com/microsoft/playwright-mcp) -- browser automation via MCP
- Python 3.12+, Node.js v18+

---

## Requirements

- Python 3.12 or higher (3.9 will not work)
- Node.js v18 or higher
- An Anthropic account (for `claude login`)
- An Arcade AI account and MCP Gateway
- Accounts on Linear, GitHub, and Slack

---

## Environment Variables

| Variable | Description | Required |
|---|---|---|
| `ARCADE_API_KEY` | Arcade API key from [arcade.dev/dashboard/api-keys](https://api.arcade.dev/dashboard/api-keys) | Yes |
| `ARCADE_GATEWAY_SLUG` | Your Arcade MCP gateway slug | Yes |
| `ARCADE_USER_ID` | Your email for user tracking | Recommended |
| `GENERATIONS_BASE_PATH` | Base directory for generated projects (default: `./generations`) | No |
| `GITHUB_REPO` | GitHub repo in format `owner/repo` for auto-push | No |
| `SLACK_CHANNEL` | Slack channel name without `#` for notifications | No |
| `ORCHESTRATOR_MODEL` | Model for orchestrator: haiku, sonnet, opus (default: haiku) | No |
| `LINEAR_AGENT_MODEL` | Model for Linear agent (default: haiku) | No |
| `CODING_AGENT_MODEL` | Model for coding agent (default: sonnet) | No |
| `GITHUB_AGENT_MODEL` | Model for GitHub agent (default: haiku) | No |
| `SLACK_AGENT_MODEL` | Model for Slack agent (default: haiku) | No |

---

## Service Setup

### Linear

- Have a Linear workspace with at least one team
- Add Linear tools to your Arcade gateway
- The orchestrator will automatically detect your team and create projects

### GitHub (Optional)

1. Create a GitHub repository (the agent cannot create repos)
2. Add GitHub tools to your Arcade gateway
3. Set `GITHUB_REPO=owner/repo-name` in `.env`

### Slack (Optional)

1. Create a Slack channel -- agents cannot create channels
2. Add Slack tools to your Arcade gateway
3. Set `SLACK_CHANNEL=channel-name` in `.env` (no `#`)

---

## Customization

**Change the application being built** -- edit `prompts/app_spec.txt` to specify a different app.

**Adjust how many issues are created** -- edit `prompts/initializer_task.md` to change the issue count on first run.

**Modify allowed bash commands** -- edit `security.py` to add or remove commands from `ALLOWED_COMMANDS`.

---

## Quick Start

See [SETUP.md](./SETUP.md) for the full step-by-step guide.

**After setup, run the agent with:**

```bash
source venv/bin/activate
python3.12 autonomous_agent_demo.py --project-dir my-app
```

Generated projects are created in the `generations/` folder.

**Every time you return:**

```bash
cd path/to/agent_harness
source venv/bin/activate
python3.12 autonomous_agent_demo.py --project-dir my-app
```

Monitor progress in Linear, GitHub, and Slack.

---

## Generated Project Structure

When the agent runs, it creates an isolated project directory with its own git repo:

```
generations/my-app/
├── .linear_project.json      # Linear project state (session marker)
├── app_spec.txt              # Copied specification
├── init.sh                   # Environment setup script
├── .claude_settings.json     # Security settings
├── .git/                     # Separate git repository
└── [application files]       # Generated application code
```

---

## MCP Servers Used

| Server | Transport | Purpose |
|---|---|---|
| **Arcade Gateway** | HTTP | Unified access to Linear, GitHub, and Slack |
| **Playwright** | stdio | Browser automation for UI testing |

The Arcade Gateway provides access to:
- **Linear** -- project management, issues, status, comments (39 tools)
- **GitHub** -- repository operations, commits, PRs, branches (46 tools, optional)
- **Slack** -- messaging and notifications (8 tools, optional)

---

## Security Model

This project uses defense-in-depth security (see `security.py` and `client.py`):

1. **OS-level Sandbox** -- bash commands run in an isolated environment
2. **Filesystem Restrictions** -- file operations restricted to the project directory only
3. **Bash Allowlist** -- only specific commands are permitted (npm, node, git, curl, rm with validation, etc.)
4. **MCP Permissions** -- tools explicitly listed and allowed in security settings
5. **Dangerous Command Validation** -- commands like `rm` are validated to prevent system directory deletion

---

## Viewing Progress

**Linear** -- view the project created by the orchestrator, watch real-time status changes (Todo → In Progress → Done), read implementation comments on each issue, and check session summaries on the META issue.

**GitHub** *(if configured)* -- view commits pushed to your repository and review pull requests created by the GitHub agent.

**Slack** *(if configured)* -- receive progress updates in your configured channel and get notified when features are completed.

---

## Project Structure

```
agent_harness/
├── autonomous_agent_demo.py   # Entry point -- run this
├── agent.py                   # Core agent loop and session logic
├── client.py                  # Claude SDK client configuration
├── arcade_config.py           # Arcade MCP Gateway setup and tool definitions
├── authorize_arcade.py        # OAuth authorization script for Linear/GitHub/Slack
├── prompts.py                 # Prompt loading utilities
├── progress.py                # Session progress tracking
├── security.py                # Bash command security hooks
├── agents/
│   ├── definitions.py         # Subagent definitions (Linear, Coding, GitHub, Slack)
│   └── orchestrator.py        # Orchestrator logic
├── prompts/
│   ├── orchestrator_prompt.md
│   ├── coding_agent_prompt.md
│   ├── linear_agent_prompt.md
│   ├── github_agent_prompt.md
│   ├── slack_agent_prompt.md
│   └── example_app_specs/     # Example project specs to feed the agent
├── .env.example               # Environment variable template
├── requirements.txt           # Python dependencies
└── SETUP.md                   # Full setup guide
```

---

## License

MIT License -- see [LICENSE](./LICENSE) for details.
