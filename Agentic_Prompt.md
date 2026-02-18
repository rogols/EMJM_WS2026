# AGENTIC_PROMPT

Use the repository workflow defined in `AGENTS.md`.

Load input from:
`content/Portfolio_Input.md`

Run the full workflow autonomously without asking for user intervention between steps:

1. Use `portfolio-content` to create validated portfolio structure.
2. Use `portfolio-design` to implement v1 and write:
   `outputs/agentic-portfolio-v1.html`
3. Use `git-checkpoint` to create a local commit for v1:
   - files: `outputs/agentic-portfolio-v1.html`
   - message: `agentic: v1 portfolio output`
4. Use `portfolio-evaluator` to critique v1 and produce prioritized, constructive improvements.
5. Use `portfolio-design` again to apply those improvements and write:
   `outputs/agentic-portfolio-v2.html`
6. Use `git-checkpoint` to create a local commit for v2:
   - files: `outputs/agentic-portfolio-v2.html`
   - message: `agentic: v2 portfolio output after critique`

Acceptance checks for both versions:
- Skimmable in under 30 seconds
- Clear section hierarchy
- No fabricated achievements
- Mobile readable
- Single file only
- Tailwind CDN only

Boundaries:
- Single HTML files only
- Tailwind CDN only
- No fabricated achievements
- Prioritize clarity and hierarchy over decoration
- Do not push
- Do not create or switch branches
- Commit only explicit workflow files

When complete, summarize:
- What changed from v1 to v2
- Why those changes were made
- v1 and v2 commit hashes
