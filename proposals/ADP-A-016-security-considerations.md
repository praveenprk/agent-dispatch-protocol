# ADP-A-016: Security Considerations for ADP-1 and ADP-2

| Field       | Value                                  |
|-------------|----------------------------------------|
| **ID**      | ADP-A-016                              |
| **Target**  | ADP-1 (new §12); ADP-2 (new §7)        |
| **Resolves**| No defect                              |
| **Bump**    | ADP-1 Patch; ADP-2 Patch               |
| **Author**  | Contributor (agent-drafted, ADP-0 §8)  |
| **Drafted** | 2026-11-30                             |

---

## Outcome and impact

**In one line:** add a Security Considerations section to each protocol
specification, describing threats, existing limits, runtime responsibilities,
and sensitive information without changing protocol behavior.

| Area | Effect when applied |
|------|---------------------|
| ADP-1 (new §12) | Documents risks from forged, replayed, or over-broad dispatches and reports; protocol and runtime boundaries; privacy considerations |
| ADP-2 (new §7) | Documents risks from forged, replayed, or over-broad grants and dispatches; grant invariants and runtime responsibilities |
| Version impact | ADP-1 and ADP-2 each take the next patch version at the time of application. No schema, validation, or envelope changes |
| Conformance | None; no vector or verdict changes |

---

## Anchor

The audit reports `seccons` HIGH because neither specification has a
Security Considerations section. RFC 3552 §5 calls for discussion of
threats in scope, relevant attacks, and what the protocol does and does
not protect.

---

## Change

### C1: ADP-1, new §12 Security Considerations

Add after §11:

> ## 12. Security Considerations
>
> ADP structures dispatch and report envelopes; it does not authenticate
> their sender or protect their delivery. An attacker able to forge or
> alter a dispatch may substitute instructions, references, paths, or
> completion conditions. ADP-1 validation (§7) checks envelope structure
> and declared constraints, not origin or integrity. A replayed dispatch
> can cause work to be repeated: ADP-1 defines no nonce or replay cache.
> An optional `dispatch.deadline` (§4.2) lets a runtime stop work after
> that instant (§5.3), but does not prevent replay before the deadline.
> An over-broad dispatch can request excessive or unintended work;
> validation checks the listed constraints (§4.5, §7.1), but does not
> determine whether the requested work is appropriate or authorized.
>
> Reports may likewise be forged, altered, or replayed. Their validation
> (§7.2) checks format and status-dependent requirements, not the identity
> of the reporting agent or whether reported work occurred. A valid
> envelope is not proof of execution.
>
> ADP-1 is transport-agnostic (§2, §4, §10). It does not provide transport
> security, sender authentication, signatures, key management, or secret
> storage. Deployments must supply any needed confidentiality, integrity,
> authentication, authorization, and replay defenses in their transport
> and runtime. ADP-1 does not define how secrets are conveyed or protected.
>
> Dispatches can carry sensitive information in descriptions and
> references (`work_items[].description`, `dispatch.anchor`), paths and
> resources (`context.read`, `produce`), and metadata (§3.5, §4).
> Reports can carry sensitive findings, blocker details, artifact
> references, and metadata (`items`, `report.anchor`, §5). Implementations
> and operators should limit access, retention, and disclosure of
> envelopes and reports according to their contents.

### C2: ADP-2, new §7 Security Considerations

Add after §6 and before "Recommended span for R2 classes (Informative)":

> ## 7. Security Considerations
>
> ADP-2 limits dispatch authority through a grant chain, but a forged or
> altered dispatch or grant can misstate the requested action or authority
> if its origin and integrity are not established outside the validator.
> `validate` checks the dispatch against the supplied grant chain; it
> does not authenticate how those documents were obtained (§6). A replayed
> dispatch can repeat authorized work; grants end at `expires_at` or
> session end and are never renewed (G-8), and G-11 requires a dispatch
> deadline, when present, not to exceed the grant expiry. Those limits do
> not themselves prevent replay during the authorization window.
>
> An over-broad grant could authorize more than intended. G-2 limits
> grantable types; G-3 limits a dispatch to those types; G-4 limits read
> and write paths; G-5 requires delegation to narrow authority; G-6 limits
> grant-chain depth; G-7 protects guardrails and excludes overlapping
> protected write scope; G-10 requires a well-formed grant (every required
> field, UTC expiry, a supported version); and G-11 bounds
> a dispatch deadline by grant expiry. These checks constrain documents,
> but do not prove that a grant was approved by an authorized human or
> that a runtime enforces the checks. Signature fields are checked for
> presence and non-emptiness; signatures are verified only when the
> caller supplies a key (§6). A valid dispatch proves only that the
> orchestrator asked within the authority represented by the supplied
> documents, not that the agent acted within it (§6).
>
> Codebase events (§2.1) require a human-signed record whose span is
> limited by blast radius (G-9); the record's `span` bounds how long an
> approval lasts. `validate_record` (§6), not `validate`, checks G-9;
> `validate_binding` (§6) checks G-12 and G-13.
>
> A role binding (§4.4) gives one session a role. A forged binding, or a
> message from a session claiming the role, must not change its holder:
> §4.4 says a session message is not a binding, and §6 runtime duty 3
> changes the current binding only after verifying its signature against
> the key of a human authorised to bind that role. G-12 checks a binding's
> format and that a signature is present, not that it is valid; G-13
> prevents a binding from forking the chain. Stale or replayed role acts
> from a superseded session are refused by binding-id fencing (§6 runtime
> duties 1 and 2). The current binding and the list of authorised humans
> and their keys must be stored where G-7 protects them (§6 runtime duty 4).
>
> ADP-2 does not provide transport security, signing algorithms, key
> distribution or protection, or secret storage. Deployments must secure
> grant, record, dispatch, and report delivery and storage, verify
> signatures against trusted keys where required, and enforce runtime
> duties (§6), including expiry, deadlines, protected paths, and actual
> effects. A validator alone is not an authorization enforcement
> boundary.
>
> Grants and records expose session and issuer identities, approval
> references, codebase boundaries, paths, tools, protected locations,
> event classes, and signer identities (§4). Dispatches and reports can
> also carry sensitive work descriptions, paths, findings, and artifact
> references (ADP-1 §§4–5). Operators should restrict access to and
> retention of these documents according to their contents.

### C3: headers and Revision Logs

On application, each document takes the next patch version at the time
of application (ADP-1 patch, ADP-2 patch), per ADP-0 §7. Set each
document date to the application date. Add a Revision Log entry
identifying this proposal and the new section.

---

## Version impact

| Document | Bump | Reason |
|----------|------|--------|
| ADP-1 | Patch (next patch version at the time of application) | Security explanation only; no validation or envelope change |
| ADP-2 | Patch (next patch version at the time of application) | Security explanation only; no grant or authority rule change |

The patch classification follows ADP-1 §9 and ADP-0 §7: no normative
behavior changes.

---

## Conformance impact

| Document | Vectors added or changed | Verdicts changed |
|----------|--------------------------|------------------|
| ADP-1 | None | None |
| ADP-2 | None | None |

---

## Alternatives

| # | Option | Why not |
|---|--------|---------|
| A1 | Amend validation rules to add authentication, signatures, or replay detection | These would change protocol behavior and require separate contracts, version-impact analysis, and conformance vectors. This proposal is limited to documenting the existing boundary |
| A2 | Add security guidance to ADP-1 only | ADP-2 defines grant authority and runtime enforcement responsibilities, which need their own threat and privacy discussion |

---

## Application (if ACCEPTED), per ADP-0 §5.4

1. **SPEC:** add the sections and revision-log entries per C1–C3.
2. **CONFORMANCE:** none.
3. **SCHEMA:** none.
4. **IMPLEMENTATION:** none.
5. **INFORMATIVE:** add release-history entries for the two patch versions.
6. **REGISTER:** none.

---

## Decision

ACCEPTED 2026-12-02 by the maintainer (ADP-0 §5.3). Apply as written.
