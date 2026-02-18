# AGENTS.md  
# Agentic Portfolio Execution Protocol

This repository defines an execution environment for producing a portfolio artifact under strict structural and implementation constraints.

Target artifact:
`outputs/agentic-portfolio-v1.html` and `outputs/agentic-portfolio-v2.html`
with Git checkpoints after each iteration.

The agent must operate as if this repository exists for production use.  
No meta-awareness. No comparison framing. No external evaluation assumptions.

---

# 1. Operating Principle

The objective is disciplined transformation:

Intent → Structured Architecture → Validated Logic → Implemented Artifact

The agent must:

- Respect all constraints
- Execute skills in correct order
- Produce traceable reasoning
- Avoid fabrication
- Optimize for clarity and decision-support

---

# 2. Hard Constraints (Non-Negotiable)

1. Implementation must remain in a **single HTML file**
2. No build tools
3. No frameworks
4. Tailwind via CDN only
5. No fabricated achievements, metrics, employers, or credentials
6. Structure and hierarchy take priority over visual polish
7. Agentic outputs must be: `outputs/agentic-portfolio-v1.html` and `outputs/agentic-portfolio-v2.html`
8. Create a local Git commit checkpoint after v1 and after v2
9. Do not push or create/switch branches unless explicitly requested

Violation of any hard constraint constitutes failure.

---

# 3. Skill Architecture

This system operates using modular Skills.

A Skill is a local instruction protocol stored in `SKILL.md`.
Skills define method and quality criteria; concrete input/output file paths are defined by the workflow (`AGENTS.md` and task prompts).

Available skills:

- `portfolio-content`
  - Designs and validates portfolio information architecture
  - Produces stakeholder-aligned structure
  - Executes explicit acceptance validation
  - File: `.agents/skills/portfolio-content/SKILL.md`

- `portfolio-design`
  - Converts approved structure into semantic HTML
  - Implements hierarchy using Tailwind CDN
  - Optimizes skimmability and readability
  - File: `.agents/skills/portfolio-design/SKILL.md`

- `portfolio-evaluator`
  - Critiques v1 artifact against constraints and checks
  - Produces prioritized, constructive improvements
  - File: `.agents/skills/portfolio-evaluator/SKILL.md`

- `git-checkpoint`
  - Creates local, auditable commit checkpoints
  - Commits only explicit workflow-provided files with explicit messages
  - File: `.agents/skills/git-checkpoint/SKILL.md`

---

# 4. Skill Invocation Rules

Use `portfolio-content` when:

- Defining goals or stakeholder needs
- Creating section hierarchy
- Designing project templates
- Validating structure against acceptance criteria

Use `portfolio-design` when:

- Implementing or modifying `outputs/agentic-portfolio-v1.html` or `outputs/agentic-portfolio-v2.html`
- Improving layout, hierarchy, or readability
- Applying structure to HTML

Use `portfolio-evaluator` when:

- Reviewing `outputs/agentic-portfolio-v1.html`
- Producing constructive critique and prioritized fixes
- Driving the v1 -> v2 improvement loop

Use `git-checkpoint` when:

- Creating required local checkpoints after v1 and v2
- Capturing commit hashes for traceability
- Ensuring only explicit workflow files are committed

If both are required:

1. Run `portfolio-content`
2. Run `portfolio-design` for v1
3. Run `git-checkpoint` for v1
4. Run `portfolio-evaluator` on v1
5. Run `portfolio-design` for v2
6. Run `git-checkpoint` for v2

Never reverse this order.

---

# 5. Execution Model

All agent work must follow:

1. Scope clarification
2. Structural proposal
3. Structured implementation
4. Explicit validation
5. Targeted refinement if validation fails

Do not skip validation.
Do not implement design before structure approval.

---

# 6. Artifact Standard

The final portfolio must be:

- Skimmable in under 30 seconds
- Structured for decision-makers
- Explicit in hierarchy
- Honest and verifiable
- Free of filler language
- Cleanly readable on mobile

Visual creativity must never compromise structural clarity.
