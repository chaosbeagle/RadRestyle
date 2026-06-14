# Human-in-the-Loop Review

The human reviewer controls the fact layer before report generation.

The recommended review sequence is:

1. Read the extracted fact ledger.
2. Confirm that each prior finding is correctly represented.
3. Mark outdated facts as `remove`.
4. Revise changed findings using current imaging information.
5. Add current-encounter facts that were absent from the prior report.
6. Run validation checks before rendering.
7. Review the final report draft against the ledger and source evidence.

## Reviewer Responsibilities

The reviewer should specifically check:

- laterality,
- lesion size,
- lesion count,
- anatomical location,
- temporal comparison,
- modality and contrast information,
- clinically important negatives,
- impression consistency.

## Agent Responsibilities

The agent should:

- expose uncertainty,
- preserve traceability,
- avoid inventing facts,
- ask for missing current facts when needed,
- keep style rendering separate from fact editing.

The agent should not treat a generated report as clinically final.
