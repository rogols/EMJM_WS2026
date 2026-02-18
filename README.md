# Chat vs Agentic Portfolio Workshop Starter

This repository is for a 60-minute workshop where you build the same portfolio artifact using two approaches:

1. Chat Workflow
2. Agentic Workflow

Both outputs are single-file HTML pages using Tailwind CDN only (no build step).

## Expected Outputs

- `outputs/chat-portfolio.html` from the Chat Workflow
- `outputs/agentic-portfolio-v1.html` from the first Agentic run
- `outputs/agentic-portfolio-v2.html` from the critique-improved Agentic run
- Two local Git checkpoints from the Agentic Workflow (v1 and v2 commits)
- `Results.md` (created from `Results_Template.md`)

## Prerequisites

- `git`
- `python3` or `python`
- Access to the standard ChatGPT interface (browser)
- Codex in VS Code or Codex CLI (Agentic Workflow only)
- Git identity configured (`git config user.name` and `git config user.email`)

## Repository Files You Will Use

- `Chat_Prompt.md`
- `Agentic_Prompt.md`
- `Results_Template.md`
- `content/Portfolio_Input.md`
- `outputs/chat-portfolio.html`
- `outputs/agentic-portfolio-v1.html`
- `outputs/agentic-portfolio-v2.html`

## Quick Start (Repo + Tools)

Use these steps before starting the timed workshop.

### 1. Configure Git identity first

```bash
git config --get user.name
git config --get user.email
```

If either value is empty:

```bash
git config user.name "Your Name"
git config user.email "you@example.com"
```

### 2. Create your own private repository

Source repository URL (provided by instructor):
`<WORKSHOP_REPO_URL>`

Use one of these methods:

Method A: GitHub web interface
1. Open `<WORKSHOP_REPO_URL>` on GitHub.
2. Create your own private copy (fork if allowed, otherwise "Use this template" or "Import repository").
3. Confirm your new repository visibility is `Private`.

Method B: GitHub CLI
1. Authenticate GitHub CLI (if not already authenticated):

```bash
git auth login
```

2. Create a private fork:

```bash
git repo fork <OWNER/WORKSHOP_REPO> --private --clone=false
```

### 3. Clone your private repository locally

```bash
git clone <YOUR_PRIVATE_REPO_URL>
cd <YOUR_REPO_NAME>
```

### 4. Set up Codex for the Agentic Workflow

Choose one option:

Option A: VS Code extension
1. Open VS Code.
2. Install the Codex extension.
3. Open this repository folder.
4. Sign in if prompted.

Option B: Codex CLI
1. Install Codex CLI in your environment.
2. Verify installation:

```bash
codex --version
```

3. Run Codex from this repository root when starting the Agentic Workflow.

### 5. Create your results log

```bash
cp Results_Template.md Results.md
```

Keep this repository open locally for:
- Pasting the ChatGPT HTML result into `outputs/chat-portfolio.html`
- Running the Agentic Workflow in Codex
- Local preview and final submission artifacts

## Workshop Instructions (60 Minutes)

### 1. Setup (5 min)

1. Confirm the output files exist:
- `outputs/chat-portfolio.html`
- `outputs/agentic-portfolio-v1.html`
- `outputs/agentic-portfolio-v2.html`
2. Confirm `Results.md` exists in the repository root.
3. Keep `Results.md` open while working.
4. Confirm Git identity is configured:
- `git config --get user.name`
- `git config --get user.email`

### 2. Chat Workflow (15 min)

1. Open the standard ChatGPT interface in your browser.
2. Paste the full content of `Chat_Prompt.md`.
3. Let the workflow complete.
4. Copy the final HTML response from ChatGPT.
5. Paste it into `outputs/chat-portfolio.html` in this repository.
6. Verify that `outputs/chat-portfolio.html` was updated.
7. In `Results.md`, record:
- What is generic?
- What is missing?
- What assumptions appear without being requested?

### 3. Agentic Workflow (25 min)

1. Fill `content/Portfolio_Input.md` with realistic input data.
2. Start a new Codex chat (Codex is used only for the Agentic Workflow).
3. Paste the full content of `Agentic_Prompt.md`.
4. Let the workflow run autonomously:
- Build v1
- Commit v1 checkpoint
- Critique v1
- Produce improved v2
- Commit v2 checkpoint
5. Verify both files were updated:
- `outputs/agentic-portfolio-v1.html`
- `outputs/agentic-portfolio-v2.html`
6. Verify two local commits exist:
- `git log --oneline -2`
7. In `Results.md`, record:
- Main critique points
- Main improvements from v1 to v2
- v1 and v2 commit hashes

### 4. Discussion and Reflection (15 min)

1. Compare iterative chat workflow vs autonomous agentic workflow outputs and process quality.
2. Add five reflection bullets in `Results.md`.
3. Prepare to present both outputs.

## Preview Locally

Run one of these commands:

```bash
python3 -m http.server 8000 --bind 0.0.0.0
```

```bash
python -m http.server 8000 --bind 0.0.0.0
```

Then open:

- `http://localhost:8000/outputs/chat-portfolio.html`
- `http://localhost:8000/outputs/agentic-portfolio-v1.html`
- `http://localhost:8000/outputs/agentic-portfolio-v2.html`

## Agent Setup (Reference)

- `AGENTS.md` defines repository-level constraints.
- `.agents/skills/portfolio-content/SKILL.md` handles structure and validation.
- `.agents/skills/portfolio-design/SKILL.md` handles HTML/Tailwind implementation.
- `.agents/skills/portfolio-evaluator/SKILL.md` handles critique and improvement guidance.
- `.agents/skills/git-checkpoint/SKILL.md` handles local Git checkpoints.

## Submission

- Email final `Results.md` to `Roger.Olsson@miun.se`.
- Present results by running the local server and showing the three output pages.

## AI Disclosure

Record tools used and key human validation decisions in `Results.md`.

## License

This workshop starter is shared for reuse with attribution; see `LICENSE`.
