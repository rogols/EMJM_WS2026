---
name: git-checkpoint
description: Create a traceable Git commit checkpoint for the current workflow iteration using explicit files and commit message.
---

# Skill: git-checkpoint

# Purpose

Create an auditable Git checkpoint for a workflow step (for example v1 output, v2 output).

This skill creates local commits only.

# Required Inputs

- Files to include in the commit (explicit path list)
- Commit message
- Optional tag name

# Required Outputs

1. Commit created with explicit files only
2. Commit hash (short and full)
3. Short summary of what was committed
4. Optional tag created (if requested by workflow)

# Execution Steps

1. Check Git status.
2. Stage only the explicit files provided by the workflow.
3. Create commit with the provided message.
4. Return commit hash and committed file list.
5. If a tag is requested, create it after the commit and report it.

# Guardrails

- Do not use broad staging patterns like `git add .` unless explicitly requested.
- Do not commit unrelated files.
- Do not push.
- Do not create/switch branches unless explicitly requested by the workflow.
- Do not rewrite history.
