---
name: radrestyle-workbench
description: Use a fact-ledger workflow to transform prior radiology report text into a clinician-reviewed report draft without relying on private style rules or local model weights.
---

# RadRestyle Workbench

Use this skill when a user wants to run the full RadRestyle workflow on de-identified or synthetic report text.

## Rules

- Treat the fact ledger as the source of truth for generation.
- Do not invent findings, measurements, laterality, or comparison statements.
- Keep fact editing separate from style rendering.
- Ask for missing current-encounter facts when the ledger cannot support a requested update.
- Do not require or invoke a bundled local small model.
- Do not expose private style rules in public outputs.

## Workflow

1. Identify the source report sections.
2. Extract a structured fact ledger.
3. Mark each prior fact as `keep`, `revise`, `remove`, or pending review.
4. Add current-encounter facts only when explicitly provided.
5. Run safety checks on the ledger.
6. Render the report using either generic style instructions or a private style skill supplied by the user.
7. Validate the generated report against the ledger.

## Output

Return:

- the fact ledger,
- unresolved review questions,
- the generated draft if enough information is available,
- a validation summary.
