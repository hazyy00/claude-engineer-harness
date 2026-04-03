# Agent Harness — Setup Guide

---

## Prerequisites

Before you start, make sure you have the following:

- **Python 3.12** -- the SDK requires 3.10+, Python 3.9 will not work
- **Node.js v18 or later** -- required for the Claude Code CLI and Playwright MCP
- **Git** -- for cloning the repository
- **Homebrew** (Mac) -- recommended for installing Python and Node
- Accounts on **Linear**, **GitHub**, and **Slack**
- An **Anthropic account** -- for `claude login` (no API key needed in `.env`)
- An **Arcade AI account** -- from [arcade.dev](https://arcade.dev)

---

## Step 1: Install Python 3.12

On Mac, run this from anywhere in your terminal:

```bash
brew install python@3.12
```

Verify:

```bash
python3.12 --version
```

---

## Step 2: Install Node.js

If you don't have Node.js v18+:

```bash
brew install node
```

Verify:

```bash
node --version
```

---

## Step 3: Install the Claude Code CLI

This is a global install -- run it from anywhere:

```bash
npm install -g @anthropic-ai/claude-code
```

Verify:

```bash
claude --version
```

---

## Step 4: Log In to Claude

The agent uses your Claude account for authentication -- no API key in `.env` needed. Run:

```bash
claude login
```

Follow the prompts to authenticate with your Anthropic account. You only need to do this once.

---

## Step 5: Clone the Repository

Navigate to the folder where you want to keep the project, then clone:

```bash
cd ~/Desktop/harness
git clone https://github.com/YOUR_USERNAME/YOUR_REPO.git
cd YOUR_REPO
```

**All remaining steps must be run from inside this folder.**

---

## Step 6: Create a Virtual Environment and Install Dependencies

```bash
python3.12 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

After running `source venv/bin/activate` you will see `(venv)` at the start of your terminal prompt. This confirms the environment is active.

---

## Step 7: Create Your Arcade MCP Gateway

This is a critical step that must be done before configuring your `.env`.

1. Go to [https://api.arcade.dev/dashboard/mcp-gateways](https://api.arcade.dev/dashboard/mcp-gateways)
2. Create a new gateway and give it a name (e.g., `my-engineer`)
3. Add the following tool sets to your gateway: **Linear**, **GitHub**, and **Slack**
4. Note the **gateway slug** (the URL-friendly name) -- you will need it for `.env`

Also grab your **API key** from [https://api.arcade.dev/dashboard/api-keys](https://api.arcade.dev/dashboard/api-keys). It should start with `arc_`.

---

## Step 8: Configure Environment Variables

Copy the example env file:

```bash
cp .env.example .env
```

Open it in TextEdit:

```bash
open -e .env
```

Or in VS Code:

```bash
code .env
```

Fill in the required values:

```env
ARCADE_API_KEY=arc_xxxxxxxxxxxxx       # from Arcade dashboard, must start with arc_
ARCADE_GATEWAY_SLUG=your-gateway-slug  # the slug you created in Step 7
ARCADE_USER_ID=you@example.com         # your email address
SLACK_CHANNEL=your-channel-name        # existing Slack channel, no # symbol
```

Optional values are documented inside `.env.example`.

---

## Step 9: Authorize External Services via Arcade

This connects your Linear, GitHub, and Slack accounts via OAuth:

```bash
python3.12 authorize_arcade.py
```

The script will print authorization links -- click each one and approve access in your browser. You only need to do this once.

You can also authorize individual services if needed:

```bash
python3.12 authorize_arcade.py linear
python3.12 authorize_arcade.py github
python3.12 authorize_arcade.py slack
```

---

## Step 10: Configure Your External Services

Before running the agent, make sure you have:

1. **Linear** -- a team and project set up where the agent can create issues
2. **GitHub** -- a repository the agent can push branches and open PRs to (create it on GitHub first -- the agent cannot create repos)
3. **Slack** -- an existing channel the agent can post updates to (the agent cannot create channels)

---

## Step 11: Run the Agent

Run the agent and give it a project directory name:

```bash
python3.12 autonomous_agent_demo.py --project-dir my-app
```

The `--project-dir` is the name of the folder your generated app will be created in. It will appear inside the `generations/` folder by default.

**Important: The first run takes 10-20+ minutes.** The agent is creating Linear issues and setting up the project. It may look like it is hanging -- it is not. Watch for `[Tool: ...]` output in the terminal.

Other useful flags:

```bash
# Limit iterations for testing
python3.12 autonomous_agent_demo.py --project-dir my-app --max-iterations 5

# Use a more capable model for the orchestrator
python3.12 autonomous_agent_demo.py --project-dir my-app --model sonnet

# Use a custom output folder
python3.12 autonomous_agent_demo.py --generations-base ~/projects/ai --project-dir my-app
```

If the agent is interrupted, just run the same command again to resume where it left off.

---

## Step 12: Monitor Progress

While the agent runs, open these in your browser:

- **[Linear](https://linear.app)** -- watch issues get created and status update
- **[GitHub](https://github.com)** -- watch branches and pull requests appear
- **[Slack](https://slack.com)** -- receive progress updates in your channel
- **[Arcade Dashboard](https://arcade.dev)** -- check here for any auth issues

---

## Step 13: Review the Output

When the agent finishes, it will print instructions for running the generated app. Your project files will be in:

```
generations/my-app/
```

Review the pull request on GitHub and merge when ready. The agent does not auto-merge -- final approval is always yours.

---

## Every Time You Return

The one-time setup is done. Each time you open a new terminal:

```bash
cd ~/Desktop/harness/YOUR_REPO
source venv/bin/activate
python3.12 autonomous_agent_demo.py --project-dir my-app
```

Then open these to monitor:

- **[Linear](https://linear.app)**
- **[GitHub](https://github.com)**
- **[Slack](https://slack.com)**
- **[Arcade Dashboard](https://arcade.dev)**

---

## Troubleshooting

**`python: command not found`** -- On Mac, use `python3` or `python3.12` instead.

**`claude-agent-sdk` has no matching versions** -- Your Python version is too old. Install Python 3.12:
```bash
brew install python@3.12
```

**`externally-managed-environment` error** -- Use a virtual environment. See Step 6.

**`Missing Claude authentication`** -- Run `claude login` and authenticate with your Anthropic account.

**`ARCADE_API_KEY appears invalid`** -- Your key must start with `arc_`. Get it from [arcade.dev/dashboard/api-keys](https://api.arcade.dev/dashboard/api-keys).

**`ARCADE_GATEWAY_SLUG not set` or gateway errors** -- Make sure you created a gateway at [arcade.dev/dashboard/mcp-gateways](https://api.arcade.dev/dashboard/mcp-gateways) and added Linear, GitHub, and Slack tools to it.

**OAuth errors on startup** -- Re-run `python3.12 authorize_arcade.py` and re-authorize the affected service.

**Agent appears to hang on first run** -- This is normal. The first run takes 10-20+ minutes. Watch for `[Tool: ...]` output to confirm it is working.

**`No such file or directory: main.py`** -- The correct entry point is `autonomous_agent_demo.py`, not `main.py`.

**`Claude Code CLI not found`** -- Confirm Node.js is installed and `npm install -g` completed. Try `npx @anthropic-ai/claude-code --version` as a fallback.
