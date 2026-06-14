---
name: fact-layer-editor
description: Extract and edit a structured clinical fact ledger from report text before any report-style rendering.
---

# Fact Layer Editor

Use this skill to build or revise the RadRestyle fact ledger.

## Ledger Actions

- `keep`: retain a prior fact.
- `revise`: update a prior fact.
- `add`: insert a new current-encounter fact.
- `remove`: suppress a prior fact from the new report.

## Extraction Requirements

For each fact, capture:

- anatomy,
- finding,
- measurement if present,
- temporal status,
- source evidence,
- confidence,
- whether human review is required.

## Editing Requirements

When revising a fact:

- preserve the original evidence where useful,
- add a reviewer note explaining the change,
- keep measurements and units explicit,
- avoid changing report style at this step.

## Safety

If a fact is ambiguous, mark `requires_review: true` instead of resolving it silently.
