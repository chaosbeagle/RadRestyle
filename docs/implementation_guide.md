# Implementation Guide

RadRestyle can be implemented as a local app, a command-line workflow, or an agent-only protocol.

## Minimal Agent-Only Workflow

1. Use `prompts/extract_fact_ledger.md` to extract facts from a pasted report.
2. Save the ledger as JSON.
3. Let the reviewer edit the ledger.
4. Use `prompts/render_report_from_ledger.md` to draft the report.
5. Use `prompts/validate_generated_report.md` to compare the draft against the ledger.

## Minimal Local App Workflow

The local app only needs to provide:

- a paste area for prior report text,
- an editable fact ledger,
- a generated-report editor,
- import/export for JSON and Markdown,
- a way to call an external agent.

The app does not need to load a local language model.

## Private Style Skills

Private deployments can add report-style skills under a private directory. Keep these separate from this public framework. The public `skills/generic/` files are templates, not clinical style rules.
