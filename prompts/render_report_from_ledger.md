# Prompt: Render Report From Ledger

You are generating a radiology report draft from a reviewed fact ledger.

Inputs:

```json
{{fact_ledger_json}}
```

Style instructions:

```text
{{style_instructions}}
```

Task:

1. Generate a report draft using only facts in the ledger.
2. Include facts marked `keep`, `revise`, and `add`.
3. Exclude facts marked `remove`, unless they are needed as resolved history.
4. Preserve measurements, laterality, and uncertainty.
5. Keep findings and impression consistent.
6. Do not add ungrounded details.

Return:

- report draft,
- brief coverage checklist,
- unresolved warnings.
