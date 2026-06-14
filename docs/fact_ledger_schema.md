# Fact Ledger Schema

The fact ledger is the central control object in RadRestyle.

It should be readable by both humans and agents. The schema in `schemas/fact_ledger.schema.json` is intentionally conservative and can be extended for local use.

## Top-Level Fields

- `case_id`: synthetic or local case identifier.
- `source_type`: where the source text came from, such as `prior_report`.
- `modality`: imaging modality.
- `body_region`: general body region.
- `comparison`: comparison statement, if provided.
- `facts`: list of clinical fact objects.
- `review`: human review metadata.

## Fact Object

Each fact should include:

- `id`: stable identifier such as `F001`.
- `action`: `keep`, `revise`, `add`, or `remove`.
- `anatomy`: organ, region, lesion site, or system.
- `finding`: normalized fact text.
- `measure`: optional measurement.
- `temporal_status`: stable, improved, worsened, new, resolved, unchanged, or unknown.
- `evidence`: source sentence or reviewer-entered note.
- `confidence`: low, medium, or high.
- `requires_review`: boolean.

## Design Notes

The ledger is not meant to encode every possible radiology ontology. It is a practical handoff object between a clinician and a language model.

Extensions can add:

- lesion identifiers,
- image references,
- structured comparison fields,
- report section targets,
- uncertainty markers,
- reviewer comments.
