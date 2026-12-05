# Measurement notes: ADP-1 §6 tier compression ranges

Informative notes. This file records what the tier compression ranges in
`spec/ADP-1.md` §6 can and cannot be measured against today. It changes
no contract and defines no rule. It is input to the proposal that
resolves ADP-D-011.

## What the spec says

From `spec/ADP-1.md` §6 ("Compression Tiers"):

> ### Tier 1 — High Judgment (40–50% compression)
>
> Retains rationale, cross-references, tradeoff framing,
> `source` per work item. Agent makes irreversible decisions
> that shape downstream work.

> ### Tier 2 — Medium Judgment (55–65% compression)
>
> Retains constraints, assertion shapes, invariant references.
> Strips rationale and options-considered.

> ### Tier 3 — Low Judgment (65–75% compression)
>
> Retains directives, paths, field names, EXIT conditions.
> Strips all rationale, all cross-references beyond immediate
> source. Pure imperative.

The section also states (line 368): "Compression ratio indexed to
judgment density of the task." The "Tier Selection Guidance" table that
follows is marked Informative.

## What is missing

ADP-D-011 names three things the ranges do not define.

**Baseline (compression relative to what).** The headings give a
percentage but do not state what the percentage is taken of. "40–50%
compression" could mean the tier-1 envelope is 40–50% smaller than some
uncompressed form, or that 40–50% of something was removed. Without a
named baseline, the same envelope can yield different ratios depending on
what it is compared to.

**Unit (what is counted).** The spec does not say whether the ratio is
measured in tokens, bytes, characters, words, lines, or some other unit.
A token count and a byte count over the same text do not produce the
same ratio, and the choice matters for envelopes that contain code
paths, identifiers, and structured YAML.

**Measurement method (how the ratio is computed).** The spec does not
define the procedure: which two artifacts are compared, whether markup
or comments are included, how to normalize whitespace or serialization
differences, and what formula produces the reported percentage. Without
a method, two people measuring the same envelope can report different
numbers and neither can be shown wrong.

## What the repository offers today

Search performed (from the repository root):

```
grep -rniE 'compress|ratio|token.?count|bytes' --include='*.md' --include='*.rs' --include='*.py' .
```

Places that state a compression range or ratio (the subject of this
note):

- `spec/ADP-1.md:18` — abstract: "envelope schema, a report schema,
  compression tiers, and a validation contract."
- `spec/ADP-1.md:60` — scope: "Compression tiers for
  judgment-density-indexed verbosity".
- `spec/ADP-1.md:366` — section heading: "## 6. Compression Tiers".
- `spec/ADP-1.md:368` — "Compression ratio indexed to judgment density
  of the task."
- `spec/ADP-1.md:373` — "### Tier 1 — High Judgment (40–50%
  compression)".
- `spec/ADP-1.md:382` — "### Tier 2 — Medium Judgment (55–65%
  compression)".
- `spec/ADP-1.md:390` — "### Tier 3 — Low Judgment (65–75%
  compression)".
- `README.md:55` — "## 3 Compression Tiers".
- `README.md:57` — table row repeating the three ranges (T1 40–50%, T2
  55–65%, T3 65–75%).
- `DEFECTS.md:269` — ADP-D-011 "Says": records the same three ranges.
- `DEFECTS.md:271` — ADP-D-011 "Does": records that baseline, unit, and
  measurement method are not defined.
- `CHANGELOG.md:42` — records "compression tiers" as part of the
  initial ADP-1 1.0.0 entry (no number).

Places that mention "compression" or "bytes" but are not a measurement
baseline for the tier ranges:

- `impl/rust/src/semver.rs:54,58,65,74` and
  `impl/rust/src/v1.rs:561,646,649` — byte/character inspection used to
  parse semver and metadata keys (implementation detail, not a size or
  ratio measurement).
- `CHANGELOG.md:34,49,92,100`, `spec/ADP-1.md:579`,
  `spec/ADP-2.md:440`, `proposals/ADP-A-016-security-considerations.md`
  (multiple lines), `proposals/ADP-A-017-validator-count.md:63` —
  "Security Considerations" section titles containing the substring
  match the search pattern but are unrelated.
- `proposals/ADP-A-012-dispatch-deadline.md:200,213` and
  `proposals/ADP-A-011-scheduling-assessment.md:133` — "duration"
  matches the pattern but is about time, not size.
- `spec/ADP-0.md:40` — "restoration" matches the pattern but is
  unrelated.

Other files read: `README.md` and `impl/rust/README.md`. Neither states
a token count, a byte size, or a measured compression ratio for any
envelope. The Rust README states the crate's dependency and MSRV
properties, not envelope measurements.

What is not present: no measured token counts, no byte-size
measurements, no worked ratio calculation, no reference corpus, and no
script or command in this repository that computes a compression ratio
for an envelope.

## What a measurement would need

For a reported compression ratio to be checkable later, a measurement
would need to record at least:

- The uncompressed baseline artifact (what it is, where it lives, and
  which version/revision of it was measured).
- The compressed artifact being measured (the envelope, identified by
  path and revision).
- The unit being counted (tokens, bytes, characters, or words) and, if
  tokens, the tokenizer name and version.
- The counting procedure (what is included or excluded: markup,
  comments, whitespace, front matter, metadata).
- The formula used to compute the reported percentage (for example,
  reduction from baseline, or compressed/baseline), stated explicitly.
- The sample: which envelopes were measured, how many, and how they were
  selected, so a reader can tell whether the number is a single case or
  a range over a set.

This is a note about what would make a number auditable. It is not a
requirement.

## Open question for the maintainer

What is the baseline, unit, and measurement procedure against which the
Tier 1/2/3 compression ranges in ADP-1 §6 are defined, so that a
reported ratio can be checked for conformance?
