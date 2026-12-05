# ADP-A-020: Demote uncheckable compression ranges to informative

| Field       | Value                                      |
|-------------|--------------------------------------------|
| **ID**      | ADP-A-020                                  |
| **Target**  | Normative spec/ADP-1.md section 6          |
| **Resolves**| ADP-D-011                                  |
| **Bump**    | ADP-1 Patch                                |
| **Author**  | Contributor (agent-drafted, ADP-0 §8)      |
| **Drafted** | 2026-12-06                                 |

---

## Outcome and impact

**In one line:** remove the unmeasured compression-percentage ranges from
the normative tier headings and state them as unverified informative
targets, because no baseline, unit, or measurement method exists.

| Area | Effect when applied |
|------|---------------------|
| `spec/ADP-1.md` §6 tier headings | The `(40–50% compression)`, `(55–65% compression)`, and `(65–75% compression)` parentheticals are removed from the normative headings |
| `spec/ADP-1.md` §6 opening text | The opening sentence is qualified so it does not assert a checkable ratio without a baseline or unit |
| `spec/ADP-1.md` §6 new informative note | An Informative note records the ranges as unverified targets and names what measured data would be needed to make them normative |
| Version impact | ADP-1 takes a Patch bump (section reclassified informative per ADP-0 §3.1 and §7) |
| Conformance | None |

## Anchor

ADP-D-011 (OPEN, MEDIUM). Evidence at
`49bf19f6297e3bbf3d694dc49e7758080e255ee9`: `spec/ADP-1.md` section 6
assigns compression ranges to T1 (40–50%), T2 (55–65%), and T3 (65–75%),
but defines no baseline (compression relative to what), no unit (tokens,
bytes, or words), and no measurement method. The ranges therefore cannot
be checked, so no envelope or orchestrator can be shown conformant or
non-conformant to them. The section text "Compression ratio indexed to
judgment density of the task" names no unit and no baseline.

## Change

This proposal does **not** make the ranges checkable. It demotes them
from normative to Informative. Reason: making the ranges checkable
requires a defined baseline (what the ratio is relative to), a unit
(tokens, bytes, or words), a measurement method, and measured data that
supports the specific 40–50 / 55–65 / 65–75 values. None of those exist
in the spec today, and ADP-D-011 notes that the resolving proposal needs
measured data (the factory API cost experiment, per-station input tokens,
is a candidate source). Inventing a baseline or unit without measured
data would make the rule checkable in form but not grounded in evidence;
demoting the ungrounded numbers is the smaller, honest change until that
data exists.

Before (`spec/ADP-1.md` §6, lines 366–400):

```markdown
## 6. Compression Tiers

Compression ratio indexed to judgment density of the task.
Tier selection is orchestrator's responsibility. The protocol
defines what each tier retains and strips. Same keyword
grammar across all tiers — different density.

### Tier 1 — High Judgment (40–50% compression)

Retains rationale, cross-references, tradeoff framing,
`source` per work item. Agent makes irreversible decisions
that shape downstream work.

Use when: the agent must choose between competing options
and the wrong choice cascades.

### Tier 2 — Medium Judgment (55–65% compression)

Retains constraints, assertion shapes, invariant references.
Strips rationale and options-considered.

Use when: the agent asserts against a shape already decided,
but must interpret edge cases.

### Tier 3 — Low Judgment (65–75% compression)

Retains directives, paths, field names, EXIT conditions.
Strips all rationale, all cross-references beyond immediate
source. Pure imperative.

Use when: the agent executes a shape already decided and
tested. It needs coordinates, not cartography.
```

After:

```markdown
## 6. Compression Tiers

Compression tier is indexed to judgment density of the task.
Tier selection is the orchestrator's responsibility. The protocol
defines what each tier retains and strips. Same keyword
grammar across all tiers — different density.

### Tier 1 — High Judgment

Retains rationale, cross-references, tradeoff framing,
`source` per work item. Agent makes irreversible decisions
that shape downstream work.

Use when: the agent must choose between competing options
and the wrong choice cascades.

### Tier 2 — Medium Judgment

Retains constraints, assertion shapes, invariant references.
Strips rationale and options-considered.

Use when: the agent asserts against a shape already decided,
but must interpret edge cases.

### Tier 3 — Low Judgment

Retains directives, paths, field names, EXIT conditions.
Strips all rationale, all cross-references beyond immediate
source. Pure imperative.

Use when: the agent executes against a shape already decided
and tested. It needs coordinates, not cartography.

### Compression targets (Informative)

Earlier drafts assigned percentage compression ranges to the tiers
(T1 40–50%, T2 55–65%, T3 65–75%). Those ranges are not a conformance
requirement: no baseline (compression relative to what), no unit
(tokens, bytes, or words), and no measurement method is defined, so the
ranges cannot be checked. A future proposal MAY make them normative only
after it names the baseline, unit, and measurement method and supplies
measured data that supports the chosen values.
```

Revision-log consequence (if ACCEPTED): the ADP-1 Revision Log gains a
row recording the patch that demotes the section 6 compression ranges to
Informative and names this proposal.

Tier-heading effect: the three tier headings remain normative headings
and keep their tier numbers, names, and retain/strip/use-when content.
Only the parenthesized percentage ranges are removed from the headings.
The removed ranges are preserved as unverified history in the new
Informative subsection, not as a normative requirement.

## Version impact

| Document | Bump | Reason |
|----------|------|--------|
| ADP-1 | Patch | A normative section is partly reclassified as Informative (the uncheckable percentage ranges move under an Informative heading). ADP-0 §7 classifies "Section reclassified informative (§3.1)" as Patch. No keyword, field, validation rule, or schema changes; no validator tightening or relaxation. |

## Conformance impact

None. ADP-1 §7 defines no validation rule for compression ratio or tier
selection (V-10 checks only that `dispatch.tier` is 1, 2, or 3, and
section 6 already states "Validators check only that `dispatch.tier` is
1, 2 or 3"). No vector is added, changed, or has its verdict flipped.

## Alternatives

| # | Option | Why not |
|---|--------|---------|
| A1 | Define a baseline, unit, and measurement method now and keep the ranges normative | No measured data supports the specific 40–50 / 55–65 / 65–75 values. ADP-D-011 notes that the resolving proposal needs measured data (the factory API cost experiment, per-station input tokens, is a candidate source). Defining a method without evidence would make the numbers checkable in form but arbitrary. |
| A2 | Delete the ranges entirely | Loses the historical target values that a future measurement proposal needs as a starting point. An Informative note preserves them without claiming conformance. |
| A3 | Add a new V-rule that checks compression ratio | Impossible until baseline, unit, method, and data exist; a validator cannot compute an undefined ratio. This would also be a larger normative change than the defect requires. |
| A4 | Leave ADP-D-011 open with no proposal | Leaves a known MEDIUM defect with no recorded path to resolution. ADP-0 §5.1 provides the proposal mechanism for resolving defects. |

## Application (if ACCEPTED), per ADP-0 §5.4

1. **SPEC:** Amend `spec/ADP-1.md` §6 as shown in "Change": remove the
   percentage parentheticals from the three tier headings, qualify the
   opening sentence, and add the "Compression targets (Informative)"
   subsection. Add a Revision Log entry naming ADP-A-020 and ADP-D-011.
   Bump the ADP-1 patch version in the document header.
2. **CONFORMANCE:** No change. No rule is added or changed.
3. **SCHEMA:** No change. `schema/dispatch.schema.json` and
   `schema/report.schema.json` are unaffected.
4. **IMPLEMENTATION:** No change. The reference implementation does not
   validate compression ratios.
5. **INFORMATIVE:** Review `examples/` and `README.md` for claims that
   treat the compression percentages as normative; update any that do.
6. **REGISTER:** Set `DEFECTS.md` entry ADP-D-011 `Status` to
   `RESOLVED` and `Resolved by` to `ADP-A-020, <commit hash>`.

## Decision
