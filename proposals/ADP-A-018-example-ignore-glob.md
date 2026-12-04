# ADP-A-018: Correct the tier 2 example's IGNORE glob

| Field       | Value                                 |
|-------------|---------------------------------------|
| **ID**      | ADP-A-018                             |
| **Target**  | Informative `examples/tier2-test.yaml` |
| **Resolves**| ADP-D-014                             |
| **Bump**    | None                                  |
| **Author**  | Contributor (agent-drafted, ADP-0 §8) |
| **Drafted** | 2026-12-05                            |

---

## Outcome and impact

**In one line:** record the already-applied correction so the example's
IGNORE glob no longer matches its own produced test file.

| Area | Effect when applied |
|------|---------------------|
| `examples/tier2-test.yaml` | The IGNORE entry names only `tests/spec/test_spec_001.py`, not the produced `test_spec_001_refund_flow.py` |
| Version impact | None; this is an informative artifact |
| Conformance | None |

## Anchor

ADP-D-014 records that the example's IGNORE glob matched its produced
file. ADP-A-014 explicitly left ADP-D-014 open; the correction was made
in commit `821a1d4`.

## Change

### C1: Narrow the IGNORE entry

Before, the IGNORE entry was `tests/spec/test_spec_0*.py`, which matches
`tests/spec/test_spec_001_refund_flow.py`.

After, it is the single-file pattern `tests/spec/test_spec_001.py`,
which does not match the produced file.

This proposal records the correction already present in
`examples/tier2-test.yaml`; no further file change is needed.

## Version impact

None. The changed artifact is informative.

## Conformance impact

None.

## Alternatives

| # | Option | Why not |
|---|--------|---------|
| A1 | Leave the defect without a proposal | ADP-0 §6 requires proposals for errata; §5.1 requires proposals for artifact changes |
| A2 | Bundle with ADP-D-027 | The defects have unrelated root causes, contrary to ADP-0 §5.1 |

## Application (if ACCEPTED), per ADP-0 §5.4

The informative correction is already present. Register ADP-D-014 as
resolved with this proposal and the commit applying the proposal.

## Decision
