---
name: style-renderer
description: Render a radiology report draft from a validated fact ledger using generic or private report-style instructions.
---

# Style Renderer

Use this skill only after the fact ledger has been reviewed.

## Inputs

- validated fact ledger,
- target report structure,
- generic or private style guide,
- optional comparison statement.

## Rendering Rules

- Do not add facts not present in the ledger.
- Do not resurrect facts marked `remove`.
- Preserve clinically meaningful uncertainty.
- Keep measurements, laterality, and temporal status faithful to the ledger.
- Ensure findings and impression are consistent.

## Output

Return:

- generated report draft,
- ledger-to-report coverage notes,
- any unresolved safety warnings.
