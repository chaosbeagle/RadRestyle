# Safety Validation

RadRestyle uses a simple principle: every meaningful statement in the generated report should be grounded in the fact ledger or in explicitly provided source text.

## Pre-Render Checks

Before report generation:

- No fact with `requires_review: true` should be silently rendered as final.
- All `add` and `revise` facts should include a reviewer-provided evidence note or current-encounter statement.
- Measurements should include units.
- Laterality should be explicit when clinically relevant.
- The comparison statement should be consistent with the intended encounter.

## Post-Render Checks

After report generation:

- Each impression item should map to one or more ledger facts.
- Removed facts should not reappear unless restated as resolved or historical.
- Findings and impression should not contradict each other.
- New findings should not be attributed to the prior report.
- No unreviewed high-risk fact should be omitted.

## Failure Modes

Common risks include:

- style rendering changes the meaning of a finding,
- measurements are rounded or copied incorrectly,
- a suppressed prior finding reappears,
- an added current finding is placed in the wrong section,
- uncertainty is removed during polishing.

The recommended response is to revise the ledger first, then regenerate. Do not patch the final report manually unless the ledger is also updated.
