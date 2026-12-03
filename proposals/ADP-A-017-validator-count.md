# ADP-A-017: Correct the ADP-2 Validator Count

| Field       | Value                                 |
|-------------|---------------------------------------|
| **ID**      | ADP-A-017                             |
| **Target**  | ADP-2 §6                              |
| **Resolves**| ADP-D-026                             |
| **Bump**    | ADP-2 Patch                           |
| **Author**  | Contributor (agent-drafted, ADP-0 §8) |
| **Drafted** | 2026-12-03                            |

---

## Outcome and impact

**In one line:** correct the stated number of ADP-2 validators from two to
three and record the next patch version, without changing any schema verdict.

| Area | Effect when applied |
|------|---------------------|
| ADP-2 §6 | Validator count agrees with the three functions listed |
| Version impact | ADP-2 takes the next patch version, 2.2.2 |
| Conformance | None; no vector, schema or verdict changes |

---

## Anchor

ADP-D-026 records that ADP-2 §6 says “Two pure functions” but names three
validator functions. The cited evidence is `grep -n "Two pure functions"
spec/ADP-2.md` → line 310.

---

## Change

### C1: ADP-2 §6 validator count

Before (spec/ADP-2.md, line 310):

> - **Validators.** Two pure functions, like ADP-1 §7:

After:

> - **Validators.** Three pure functions, like ADP-1 §7:

### C2: ADP-2 version and Revision Log

On application, update the header version and add a Revision Log entry.
The next patch version at this draft is 2.2.2 (the current version is
2.2.1); set the date to the application date.

Header before:

> | **Version**  | 2.2.1                                   |

Header after:

> | **Version**  | 2.2.2                                   |

Revision Log before:

> | 2026-12-02 | 2.2.1. §7 Security Considerations added.          |
> |            | Editorial. ADP-A-016.                            |

Revision Log after (new entry):

> | <application date> | 2.2.2. §6 validator count corrected. ADP-A-017. |

---

## Version impact

| Document | Bump | Reason |
|----------|------|--------|
| ADP-2 | Patch (2.2.2 from 2.2.1) | Erratum resolving an internal contradiction in normative text without changing any schema verdict, per ADP-0 §6 (b) and §7 |

---

## Conformance impact

None; no vector, schema or verdict changes.

---

## Alternatives

| # | Option | Why not |
|---|--------|---------|
| A1 | Edit the spec directly | Rejected by ADP-0 §5.1; normative changes require a proposal first |
| A2 | Drop the count word (“Pure functions, like ADP-1 §7:”) | Rejected; the count is useful and every other list in the spec states its size |

---

## Application (if ACCEPTED), per ADP-0 §5.4

1. **SPEC:** update §6, the version header and Revision Log per C1–C2.
2. **CONFORMANCE:** none.
3. **SCHEMA:** none.
4. **IMPLEMENTATION:** none.
5. **INFORMATIVE:** none.
6. **REGISTER:** resolve ADP-D-026 with this proposal and the application commit hash.

---

## Decision

ACCEPTED 2026-12-03 by the maintainer (ADP-0 §5.3). Apply as written.
