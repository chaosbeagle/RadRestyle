# UI Principles

This repository does not ship a private UI implementation. It documents interaction principles that can be implemented in any local app.

## Recommended Layout

A practical interface uses three working areas:

- **Left**: case list, workflow state, and examples.
- **Center**: prior report, extracted facts, current fact changes, validation checklist.
- **Right**: generated draft, target report when available, and diff view.

## Interaction Requirements

The UI should support:

- paste-first report entry,
- editable fact rows,
- explicit `keep`, `revise`, `add`, `remove` actions,
- reviewer notes attached to selected source text,
- safety warnings before rendering,
- export of the fact ledger and final draft.

## Non-Goals

The UI should not imply that the app itself is the clinical authority. Labels should communicate that the workflow is agent-assisted and clinician-reviewed.

Avoid requiring a bundled local model. The reasoning layer can be provided externally by a controlled agent session.
