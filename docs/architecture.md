# Architecture

RadRestyle separates report rewriting into three layers:

1. **Evidence layer**: source text and evidence snippets from the prior report.
2. **Fact layer**: structured clinical facts with explicit edit actions.
3. **Rendering layer**: report generation using a private style guide or institution-specific convention.

The main design constraint is that the final report should be driven by the fact layer, not by free-form model memory.

## Components

### Prior Report Ingestion

The workflow begins with pasted text or a de-identified report file. The ingestion step should preserve section boundaries when possible:

- clinical information,
- examination,
- comparison,
- findings,
- impression.

### Fact Extraction

The extractor converts the prior report into a ledger. Each entry records:

- a stable fact ID,
- anatomy or body region,
- normalized finding text,
- measurement if available,
- temporal status,
- evidence source,
- recommended action.

### Fact Editing

A clinician or reviewer edits the ledger before generation. The expected action set is:

- `keep`: preserve the prior fact,
- `revise`: change a prior fact,
- `add`: add a current-encounter fact,
- `remove`: suppress a prior fact.

### Safety Validation

Validation should happen before and after rendering:

- every generated finding should trace to a ledger item,
- every high-risk ledger item should appear in the final draft or be explicitly suppressed,
- measurements and laterality should be checked,
- new findings should be marked as added, not implied from the prior report.

### Style Rendering

Rendering is the only layer that should use a report-style guide. In a real deployment, that guide can be private. Public examples should use generic style instructions only.

## No Local Model Requirement

RadRestyle does not require a bundled local model. The reasoning layer can be:

- Codex,
- Claude Code,
- an internal LLM service,
- another controlled agent environment.

The UI or backend should not depend on loading a local small model to complete the workflow.
