---
name: portfolio-evaluator
description: Critique a portfolio output and produce prioritized, constructive improvements for the next revision.
---

# Skill: portfolio-evaluator

# Purpose

Evaluate the current portfolio artifact against constraints and acceptance checks, then produce actionable improvements for the next revision.

This skill does not edit HTML directly.

# Required Inputs

- Current portfolio artifact (path provided by the workflow)
- Constraints and acceptance checks used for the current iteration

# Required Outputs

1. Concise critique grouped by severity (`high`, `medium`, `low`)
2. Prioritized fix list (top 3-6 changes)
3. Clear improvement brief for `portfolio-design` to implement the next revision
4. Short summary of expected gains in the next revision

# Evaluation Focus

- Clarity of section hierarchy
- 30-second skimmability
- Redundancy or filler
- Stakeholder relevance
- Mobile readability
- Constraint compliance

# Guardrails

- Be constructive and specific.
- Do not request new data unless strictly necessary.
- Do not fabricate achievements or personal facts.
- Keep recommendations feasible in one revision pass.
