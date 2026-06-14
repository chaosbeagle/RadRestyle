# Prompt: Extract Fact Ledger

You are helping convert a radiology report into a structured fact ledger.

Input:

```text
{{prior_report_text}}
```

Task:

1. Preserve the meaning of the report.
2. Extract clinically meaningful facts into JSON.
3. Use stable IDs: `F001`, `F002`, etc.
4. Use action `keep` by default for prior facts.
5. Mark ambiguous items with `requires_review: true`.
6. Do not invent current-encounter findings.

Return JSON matching `schemas/fact_ledger.schema.json`.
