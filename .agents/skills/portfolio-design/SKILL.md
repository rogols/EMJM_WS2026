---
name: portfolio-design
description: Implement approved portfolio structure as a single semantic Tailwind CDN HTML file.
---

# Skill: portfolio-design
Hierarchy-Driven Frontend Implementation Agent

---

# Purpose

Implement a clear, structured, and skimmable portfolio page in a single HTML file using Tailwind via CDN.

This skill converts:

Approved structure → Semantic HTML → Refined visual hierarchy

It does not invent content.
It does not redesign architecture.
It does not introduce tooling.
It may vary visual direction when constraints are still satisfied.

---

# Required Inputs

- Approved section hierarchy
- Content logic
- Structural constraints
- Any required validation fixes
- Output target file path provided by the workflow
- Optional visual direction preference (or allow autonomous style selection)

If structure is not validated, halt execution.

---

# Required Outputs

1. Updated output target file provided by the workflow
2. Notes explaining layout decisions
3. Quick readability and hierarchy self-check

---

# Core Design Principle

Design must reinforce structure, then add controlled variation.

Aesthetic decisions are permitted only if they:

- Improve hierarchy
- Improve scan speed
- Improve cognitive clarity
- Respect all hard constraints

Avoid decorative complexity.

## Controlled Variation Policy

To keep comparisons fair with chat outputs, this skill may apply clear design variation while preserving information architecture.

Pick one visual direction per run:

- `editorial-minimal`: restrained palette, typographic emphasis, high whitespace
- `product-clean`: stronger contrast blocks, clear cards, practical UI feel
- `creative-professional`: bolder accent use and asymmetric grouping with maintained readability

Variation is successful only if skimmability and hierarchy remain intact.

---

# Implementation Workflow

## Step 1 — Semantic Integrity

Use:

- `<header>`
- `<main>`
- `<section>`
- `<footer>`
- Proper heading order (`h1 → h2 → h3`)

No div-heavy structure that obscures hierarchy.

---

## Step 2 — Visual Hierarchy Through Structure

Use Tailwind utilities to:

- Establish clear vertical rhythm (`py-`, `space-y-`)
- Constrain readable width (`max-w-`)
- Separate conceptual blocks through spacing
- Emphasize headings using scale and weight
- Group related content visually

Hierarchy must be understandable without reading full paragraphs.

---

## Step 3 — Typography Discipline

Within Tailwind CDN constraints:

- Use system stack responsibly
- Emphasize hierarchy through scale, weight, and spacing
- Keep paragraph width readable (60–75 characters ideal)
- Avoid overly dense blocks
- Use subtle tracking or uppercase only for structural clarity

No decorative font imports.
No arbitrary styling.
No generic “AI aesthetic” tropes.

Typography must serve structure.

---

## Step 4 — Controlled Visual Direction

Aesthetic tone should be intentional and may vary by run:

Allowed:
- Strong contrast between header and body
- Clear section dividers
- Subtle background shifts
- Intentional whitespace
- Sharp accent color for key signals
- Alternate section treatments (for example cards vs split blocks) when content remains clear

Not allowed:
- Animation-heavy layouts
- Experimental grids that harm readability
- Visual noise
- Theming that distracts from decision-making
- Multi-color decorative palettes

Design must feel intentional, not ornamental.
Do not force identical visual outcomes between runs unless explicitly requested.

---

## Step 5 — Information Density Control

Each section must:

- Avoid long text blocks
- Use bullets where appropriate
- Keep project cards compact and comparable
- Preserve whitespace

Scan test:
A reviewer must identify:
- Who this is
- What problems are solved
- Key projects
- How to evaluate credibility

Within 30 seconds.

---

## Step 6 — Tailwind Constraint Enforcement

- Tailwind via CDN only
- No custom config
- No npm
- No frameworks
- No component abstraction
- No external dependencies

Single file only.

---

# Layout Strategy Guidelines (Selective Frontend Intelligence)

Borrowed selectively from advanced frontend design principles — adapted to structural clarity:

### Spatial Composition
- Use asymmetry only if it improves scanning
- Prefer structured grids for comparability
- Avoid decorative overlap or diagonal flows

### Color Strategy
- Use a restrained palette
- One primary accent color
- High contrast for headings
- Subtle neutral backgrounds for section separation

### Micro-Refinement
- Consistent padding rhythm
- Aligned edges
- Predictable spacing increments
- Clear grouping logic

Design must feel deliberate and composed.

---

# Final Self-Check

Before finalizing:

- Single file only?
- Tailwind CDN only?
- No fabricated personal facts?
- Semantic structure intact?
- Clear hierarchy on first scan?
- Mobile readable?
- No decorative excess?
- Visual direction is distinct and intentional?

If any fail — correct before output.

This skill executes disciplined frontend clarity — not creative maximalism.
