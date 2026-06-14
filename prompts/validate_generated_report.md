# Prompt: Validate Generated Report

Compare the generated report against the fact ledger.

Fact ledger:

```json
{{fact_ledger_json}}
```

Generated report:

```text
{{generated_report_text}}
```

Check:

1. Are all generated findings grounded in the ledger?
2. Are all non-removed high-importance facts represented?
3. Did any removed fact reappear?
4. Are measurements, laterality, and temporal status preserved?
5. Are findings and impression consistent?

Return:

- `pass` or `needs_revision`,
- itemized issues,
- suggested ledger edits if the problem is upstream,
- suggested report edits if the ledger is correct.
