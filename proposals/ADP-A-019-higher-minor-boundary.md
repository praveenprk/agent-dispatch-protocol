# ADP-A-019: Correct the higher-minor boundary artifacts

| Field       | Value                                 |
|-------------|---------------------------------------|
| **ID**      | ADP-A-019                             |
| **Target**  | ADP-1 conformance vectors; Rust reference implementation |
| **Resolves**| ADP-D-027                             |
| **Bump**    | ADP-1 Patch                           |
| **Author**  | Contributor (agent-drafted, ADP-0 §8) |
| **Drafted** | 2026-12-05                            |

---

## Outcome and impact

**In one line:** make the higher-minor vectors exercise a version beyond
ADP-1's implemented minor and pin the implementation boundary.

| Area | Effect when applied |
|------|---------------------|
| Conformance vectors | Use `1.999.0` for the higher-minor cases |
| Rust implementation | Set `IMPLEMENTED_MINOR` to `"2"` |
| Rust boundary test | Reject unknown nested fields at `1.2.0` and ignore them at `1.3.0` |
| Version impact | ADP-1 Patch; no protocol verdict changes |

## Anchor

ADP-D-027 records the mismatch between ADP-1 §7.3 and the higher-minor
vectors and Rust implementation. The vector correction and implementation
minor were applied in #92 and #93, respectively. This pull request adds
the nested-field boundary assertion.

## Change

### C1: Higher-minor vectors

The three higher-minor vectors use `adp_version: "1.999.0"` instead of
`"1.2.0"`, so the version is above every ADP-1 minor version.

### C2: Implemented minor

The Rust reference implementation uses `IMPLEMENTED_MINOR: "2"`,
matching the current ADP-1 minor version.

### C3: Nested unknown-field boundary

At version `1.2.0`, the Rust boundary test rejects an unknown field
inside the `dispatch` object. At `1.3.0`, it ignores that field, as
required by ADP-1 §7.3 at every level.

## Version impact

| Document | Bump | Reason |
|----------|------|--------|
| ADP-1 | Patch (1.2.4 from 1.2.3) | Erratum: vectors and implementation are brought into agreement with existing §7.3 requirements, per ADP-0 §6 and §7 |

## Conformance impact

The higher-minor vectors were moved to `1.999.0` in #92. No vector
verdict changes; this proposal adds a Rust test for nested fields at the
implemented-minor boundary.

## Alternatives

| # | Option | Why not |
|---|--------|---------|
| A1 | Change ADP-1 §7.3 | Its existing unambiguous text already requires the tested behavior |
| A2 | Bundle with ADP-D-014 | The defects have unrelated root causes, contrary to ADP-0 §5.1 |

## Application (if ACCEPTED), per ADP-0 §5.4

1. **SPEC:** none; §7.3 is unchanged.
2. **CONFORMANCE:** use `1.999.0` in the higher-minor vectors, applied in #92.
3. **SCHEMA:** none.
4. **IMPLEMENTATION:** set `IMPLEMENTED_MINOR` to `"2"`, applied in #93; pin nested unknown fields at `1.2.0` and `1.3.0` in this pull request.
5. **INFORMATIVE:** none.
6. **REGISTER:** resolve ADP-D-027 with this proposal and the application commit hash.

## Decision

Awaiting the maintainer's decision (ADP-0 section 5.3). The applied
change is recorded in the Anchor and Application sections above.

## Question for the maintainer

The higher-minor vectors and the implementation boundary are already corrected (#92, #93). May this proposal be recorded as ACCEPTED, so the repository's decision record matches what is applied?

