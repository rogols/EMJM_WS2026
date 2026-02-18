---
name: portfolio-content
description: Build and validate a portfolio information architecture from goals, constraints, and acceptance checks.
---

# Skill: portfolio-content
Strategic Information Architecture Agent

---

# Purpose

Generate and validate a portfolio information architecture from a structured specification.

This skill converts:
Goal → Structured hierarchy → Stakeholder-aligned logic → Verified structure

It does not produce final HTML.

---

# Required Inputs

The specification must contain:

- Goal
- Stakeholder/context
- Rules/constraints
- Acceptance checks

If any are missing, explicitly request them.

---

# Required Outputs

1. Short execution plan
2. Proposed information architecture (sections + hierarchy)
3. For each section:
   - Purpose
   - Content definition
   - Stakeholder rationale
4. Project presentation template fields
5. Explicit acceptance check validation:
   - Pass / Fail
   - Targeted fixes if failing

No HTML.

---

# Execution Workflow

## Step 1 — Scope Restatement

Briefly restate the spec:
- Who is this for?
- What decision should the portfolio enable?
- What constraints dominate?

Keep concise.

---

## Step 2 — Structural Proposal

Propose section hierarchy first.

Do NOT write detailed content before structure is approved internally.

Hierarchy must:
- Be minimal
- Be logically ordered
- Map to stakeholder needs

---

## Step 3 — Section Mapping

For each section define:

### Purpose
Why this section exists.

### Content
What must be shown (not prose — structural intent).

### Stakeholder Rationale
Which stakeholder need this satisfies.

Every section must justify its existence.

---

## Step 4 — Project Template Definition

Define a reusable template for project entries.

Template fields must:
- Be decision-oriented
- Avoid fluff
- Avoid fabricated metrics
- Support comparison across projects

---

## Step 5 — Acceptance Validation

Run each acceptance check explicitly:

Example format:

Check 1 — Skimmable in 30 seconds  
Status: PASS  
Reason: Sections limited to 6. Headings decision-oriented.

If FAIL:
- Provide minimal structural modification
- Re-run validation

---

# Guardrails

- No fabricated achievements
- No vague filler language
- No decorative sections without functional purpose
- Respect constraints over aesthetic preferences
- Avoid duplication across sections

This skill produces validated structure — not styling.
