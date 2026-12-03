# ADP-2: Dispatch Authority

| Field        | Value                                   |
|--------------|-----------------------------------------|
| **ID**       | ADP-2                                   |
| **Title**    | Dispatch Authority                      |
| **Version**  | 2.2.2                                   |
| **Status**   | Draft                                   |
| **License**  | Apache 2.0                              |
| **Date**     | 2026-12-04                              |

---

## Conventions

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT",
"SHOULD", "SHOULD NOT", "RECOMMENDED", "NOT RECOMMENDED", "MAY", and
"OPTIONAL" in this document are to be interpreted as described in
BCP 14 (RFC 2119, RFC 8174) when, and only when, they appear in all
capitals, as shown here.

---

## 1. Terms

- **Codebase:** a version-control repository. It is identified by its
  canonical remote URL, or by its root path on one host if it has no remote.
- **Automation type:** a class of effect an agent can cause. The set of
  types is closed (§2).
- **Grant:** a document, separate from any dispatch envelope, that
  authorises a set of automation types over a scope for one session.
- **Human-signed record:** a record of an act by a named human, carrying a
  signature that can be checked against that human's key.
- **Role:** a named function in which only one session may act at a
  time, such as the reviewer whose verdicts a merge gate trusts.
- **Role act:** an act that the runtime accepts only from the holder
  of a role. Which acts these are is set by the runtime that defines
  the role.

---

## 2. Automation types

| Tier | Type | Effect | Authority |
|---|---|---|---|
| Implicit | `AT-REPORT` | Communicate with the orchestrator only | Any valid dispatch |
| Grantable | `AT-READ` | Read named paths or resources | Per-session grant |
| | `AT-VERIFY` | Run checks (tests, linters, CI status) without changing tracked state | Per-session grant |
| | `AT-WRITE` | Create or modify files inside an existing codebase | Per-session grant |
| | `AT-VCS` | Commit, push to a non-default branch, open a pull request | Per-session grant |
| | `AT-TOOL` | Call an external tool or service, such as an MCP server | Per-session grant |
| Human-signed | `AT-CODEBASE-CREATE` | Bring a codebase into existence (§2.1) | Human-signed record, span by radius (G-9) |
| | `AT-CODEBASE-DELETE` | Archive or destroy a codebase (§2.1) | Human-signed record, span by radius (G-9) |

The following are **not** automation types. No grant and no human-signed
record confers them on an agent: a ruling, approving an RFC or SPEC,
merging to a codebase's default branch, issuing or changing a grant,
and signing a role binding (§4.4).

### 2.1 Codebase events and blast radius

`AT-CODEBASE-CREATE` and `AT-CODEBASE-DELETE` each cover the event classes
below. Each class has a blast radius, R1 (contained) to R3 (irreversible or
public).

| Class | Type | Event | Reversible | Radius |
|---|---|---|---|---|
| `CREATE-SCRATCH` | create | New codebase under a declared sandbox root, with no remote | Yes | R1 |
| `CREATE-PRIVATE` | create | New codebase with a private remote inside a declared namespace | Yes | R2 |
| `CREATE-PUBLIC` | create | New codebase that is public or outside every declared namespace, including a fork | No. Once public, content can be copied | R3 |
| `DELETE-SCRATCH` | delete | Delete a `CREATE-SCRATCH` codebase made in the same cycle | Not needed. Nothing else depends on it | R1 |
| `ARCHIVE` | delete | Make a codebase read-only, keeping its history | Yes | R2 |
| `DELETE` | delete | Permanently remove a codebase, or the only copy of any of its commits | No | R3 |

These are **not** codebase events: adding or removing a worktree, creating
or deleting a non-default branch, and cloning an existing codebase (same
identity). They fall under `AT-VCS` or `AT-WRITE`. Deleting a local clone
is a `DELETE` if the clone holds commits that exist on no other copy.

A **cycle** is the span from the maintainer's approval of an RFC and SPEC
to the pull request that work produces. A **session** is one agent session
under one grant.

---

## 3. Keyword mapping

A dispatch *implies* the union of the types that its fields and work items
map to below.

| ADP-1 element | Implies | Notes |
|---|---|---|
| `READ`, `context.read[]` | `AT-READ` | Each `path` MUST match `scope.read`. |
| `IGNORE`, `context.ignore[]` | none | Narrows what the agent reads. Never needs authority. |
| `CONFIRM` | `AT-READ` | Asserts. Never writes. |
| `PRODUCE`, `produce[]` | `AT-WRITE` | Each `path` MUST match `scope.write` (§4.2). |
| `BIND` | `AT-WRITE` | A bound decision is a written record. "Irreversible" in ADP-1 §3.1 locks the decision. It does not destroy anything. |
| `SURFACE`, `DEFER`, `REPORT`, `report[]` | `AT-REPORT` | |
| `EXIT`, `exit[]` | `AT-REPORT` | |
| `ANCHOR`, `dispatch.anchor[]` | none | Carries the grant reference (§4.1). |
| *(no element)* | `AT-VERIFY`, `AT-VCS`, `AT-TOOL` | Cannot be inferred from an ADP-1 envelope: whether a condition needs anything run is not visible in it. Declared in the grant and enforced by the runtime (§6). |
| *(no element)* | `AT-CODEBASE-CREATE`, `AT-CODEBASE-DELETE` | Never inferred from a dispatch. A codebase event is authorised only by a record (§4.3, G-9) and enforced by the runtime (§6). |

`SOURCE` is not an ADP-1 keyword (ADP-1 §3.4). A work item's `source`
field implies nothing.

---

## 4. Grant document

```yaml
adp_grant_version: "2.0.0"
grant:
  id: string              # unique, never reused
  session: string         # the session this grant is bound to
  issuer: string          # orchestrator identity
  root:                   # required unless parent is present
    kind: string          # "approval" | "ruling"
    ref: [string]         # e.g. the approved RFC and SPEC
    signed_by: string
    signature: string
  parent: string          # id of the delegating grant, if any
  expires_at: string      # RFC 3339 UTC
  types: [string]         # grantable types only (§2)
  scope:
    codebases: [string]
    read: [string]        # globs
    write: [string]       # globs
    branches: [string]    # patterns; never a default branch
    tools: [string]       # "<server>/<tool>"
  protected: [string]     # globs; see G-7
```

`adp_grant_version` is the ADP-2 version the grant follows, written as
a SemVer 2.0.0 version.

Every field shown is REQUIRED, with these exceptions:

- `root` and `parent`: at least one is present;
- each key under `scope`: an absent list grants nothing.

`expires_at` is an RFC 3339 date-time in UTC, ending in `Z`. Unknown
fields are ignored. Every field that limits authority is required, so
a misspelt field fails closed.

### 4.1 Binding a dispatch to a grant

A dispatch is bound to a grant by listing the grant `id` in
`dispatch.anchor`. ADP-1 already requires that field and defines it as the
"traceable governing reference", so the binding needs no change to ADP-1.

An entry of `dispatch.anchor` is a grant id when it equals the `id` of a
grant in the grant chain given to the validator (§6). Every other entry
is an ordinary reference.

### 4.2 Paths and globs

A path is relative, uses `/` between segments, and is compared byte for
byte. A path with a leading `/`, an empty segment, or a `.` or `..`
segment matches no glob.

A glob is a path whose segments may contain `*`, which matches any run
of characters within one segment, including none. A segment that is
exactly `**` matches zero or more whole segments. No other character is
special. `scope.read`, `scope.write`, `scope.branches` and `protected`
are lists of globs. A path matches a list when it matches any glob in it.

Two globs overlap when one's literal prefix equals the other's or is a
leading run of segments of it. A literal prefix is the run of segments
before the first segment that contains `*`. Two lists overlap when any
pair of their globs overlaps. This test may report an overlap where no
single path matches both globs. It never misses one.

### 4.3 Codebase event record

```yaml
adp_record_version: "2.0.0"
record:
  id: string              # unique, never reused
  classes: [string]       # event classes (§2.1), at least one
  boundary:
    sandbox_roots: [string]
    namespaces: [string]
    codebases: [string]
    max_events: integer   # optional, at least 1
  span: string            # "event" | "session" | "cycle"
  signed_by: string
  signature: string
```

Every field is REQUIRED except `max_events`, and except the three
`boundary` lists, of which at least one is present.
`adp_record_version` follows the rule for `adp_grant_version` (§4).
A record is not a grant and never appears in a grant chain. Neither
is a role binding (§4.4).

### 4.4 Role binding

```yaml
adp_binding_version: "2.2.0"
binding:
  id: string              # unique, never reused
  role: string            # the role this binds
  session: string         # the one session that holds the role
  supersedes: string      # id of the binding this ends; see below
  handoff: string         # optional: the handoff the session read
  signed_by: string       # a human
  signature: string
```

Every field is REQUIRED except `handoff` and `supersedes`.
`supersedes` is absent only on the first binding of a role.
`adp_binding_version` follows the rule for `adp_grant_version` (§4).

A binding gives its session the role from the moment it is signed
until a binding that supersedes it is signed. For each role, the
bindings form one chain through `supersedes`, and the **current**
binding is the last one in that chain. A binding confers no
automation type. The session still needs a grant for everything it
does (G-3).

A message from a session, whatever it says, is `AT-REPORT` (§3). It
is not a binding, and it is not evidence that a binding exists or
was approved.

**Handover (Informative).** The usual order is:

1. The holder writes a handoff: the state another session needs in
   order to continue in the role.
2. The new session reads the handoff, then sends the holder a
   handshake naming its own session id and the handoff it read.
3. The holder replies with anything newer than the handoff, and
   starts no new role act.
4. A human signs a binding with `session` set to the new session and
   `supersedes` set to the holder's binding. If step 3 produced no
   reply, the human may sign anyway. The new session then reports
   that no reply came, so anything newer than the handoff is known to
   be missing.
5. The new session performs role acts. The old session's role acts
   are refused from step 4 (§6).

The two sessions may run side by side from step 2 to step 4, so that
the holder can pass on what its handoff does not contain. Only one of
them holds the role at any moment: the new session holds it from
step 4, and before step 4 its role acts are refused.

---

## 5. Invariants

- **G-1** A dispatch MUST list exactly one grant id (§4.1) in `dispatch.anchor`.
- **G-2** `grant.types` MUST contain only grantable types. A grant that
  lists a human-signed type, or anything §2 says is not an automation type,
  is invalid.
- **G-3** The types a dispatch implies (§3) MUST be a subset of the
  `types` of the grant it lists.
- **G-4** Every `context.read[].path` MUST match `scope.read`. Every
  `produce[].path` MUST match `scope.write`. Matching follows §4.2.
- **G-5** Delegation only narrows. In a child grant, `types` and each
  `scope` list MUST be subsets of the parent's, `protected` MUST be a
  superset of the parent's, and `expires_at` MUST NOT be later than the
  parent's.
- **G-6** Following `parent` links MUST reach, within 5 hops, a grant
  whose `root` is a human-signed record.
- **G-7** `scope.write` MUST NOT overlap `protected` (§4.2). `protected` MUST
  cover at least the paths where grants are stored and the paths of the
  enforcing runtime, such as hooks, guards, routing tables and agent
  contracts. An agent is never granted write access to its own guardrails.
- **G-8** A grant ends at `expires_at` or when its session ends,
  whichever comes first. A grant is never renewed. Continuing requires a
  new grant with a new root.
- **G-9** An agent MAY carry out a codebase event (§2.1) only under a
  human-signed record that is not a grant. The record (§4.3) MUST state:
  - `classes`: the event classes it covers;
  - `boundary`: the sandbox roots, namespaces or exact codebases it covers,
    plus an optional maximum event count;
  - `span`: `event`, `session` or `cycle`.

  `span` is REQUIRED and has no default. The human signer chooses it,
  within the widest span allowed for the highest radius among `classes`:

  | Radius | Allowed `span` |
  |---|---|
  | R1 | `event`, `session`, `cycle` |
  | R2 | `event`, `session` |
  | R3 | `event` only |

  An `event` record names exactly one codebase and is used once. A record
  whose `span` is wider than its radius allows is invalid.
- **G-10** A grant MUST follow §4: every required field present,
  `expires_at` in UTC, and `adp_grant_version` a SemVer 2.0.0 version
  whose major version the validator implements.
- **G-11** When a dispatch has a `dispatch.deadline` (ADP-1 §4.2), it
  MUST NOT be later than the `expires_at` of the grant it lists.
  Both are compared as instants.
- **G-12** A role binding MUST follow §4.4: every required field
  present and a non-empty string, `session` exactly one session, and
  `adp_binding_version` a SemVer
  2.0.0 version whose major version the validator implements.
- **G-13** When a current binding for the same role is given, the new
  binding's `supersedes` MUST equal that binding's `id`. When none is
  given, `supersedes` MUST be absent. A binding whose `supersedes`
  names any binding other than the current one is invalid: it would
  fork the chain.

---

## 6. Validation and enforcement

- **Validators.** Three pure functions, like ADP-1 §7:
  - `validate(dispatch, grant_chain)` checks G-1 to G-7, G-10 and G-11.
    `grant_chain` is the grant the dispatch lists and its ancestors.
  - `validate_record(record)` checks G-9 and the record format (§4.3).
  - `validate_binding(binding, current)` checks G-12 and G-13.
    `current` is the current binding for `binding.role`, or none.

  Each checks that signature fields are present and non-empty. A
  signature is verified only when the caller supplies the key.
- **Runtime.** Everything that cannot be seen in the documents is the
  job of the executing system: `AT-VERIFY`, `AT-VCS`, `AT-TOOL`,
  codebase events against their records (G-9), the coverage clause of G-7,
  G-8, the dispatch's `deadline`: the runtime stops the work when it
  passes and, if the agent has not reported, writes the `BLOCKED` report
  on the agent's behalf (ADP-1 §5.3), and what the agent actually does
  on disk. A valid dispatch proves that the orchestrator
  *asked* within its authority. It does not prove that the agent *acted*
  within it.

  For a role (§4.4), the runtime:

  1. accepts a role act only from the session of the current binding;
  2. requires every role act to carry the id of the binding it is made
     under, and refuses the act when that id is not the current
     binding's id, even if it comes from the right session;
  3. changes the current binding only by recording a binding that
     passes `validate_binding` and whose signature it has verified
     against the key of a human authorised to bind that role. A
     present signature is not enough (G-12 checks only presence, as
     the validators do for every signature). It never changes the
     current binding because of a message from a session;
  4. stores the current binding, and the list of humans authorised to
     bind each role with their keys, where G-7 protects them.

---

## 7. Security Considerations

ADP-2 limits dispatch authority through a grant chain, but a forged or
altered dispatch or grant can misstate the requested action or authority
if its origin and integrity are not established outside the validator.
`validate` checks the dispatch against the supplied grant chain; it
does not authenticate how those documents were obtained (§6). A replayed
dispatch can repeat authorized work; grants end at `expires_at` or
session end and are never renewed (G-8), and G-11 requires a dispatch
deadline, when present, not to exceed the grant expiry. Those limits do
not themselves prevent replay during the authorization window.

An over-broad grant could authorize more than intended. G-2 limits
grantable types; G-3 limits a dispatch to those types; G-4 limits read
and write paths; G-5 requires delegation to narrow authority; G-6 limits
grant-chain depth; G-7 protects guardrails and excludes overlapping
protected write scope; G-10 requires a well-formed grant (every required
field, UTC expiry, a supported version); and G-11 bounds
a dispatch deadline by grant expiry. These checks constrain documents,
but do not prove that a grant was approved by an authorized human or
that a runtime enforces the checks. Signature fields are checked for
presence and non-emptiness; signatures are verified only when the
caller supplies a key (§6). A valid dispatch proves only that the
orchestrator asked within the authority represented by the supplied
documents, not that the agent acted within it (§6).

Codebase events (§2.1) require a human-signed record whose span is
limited by blast radius (G-9); the record's `span` bounds how long an
approval lasts. `validate_record` (§6), not `validate`, checks G-9;
`validate_binding` (§6) checks G-12 and G-13.

A role binding (§4.4) gives one session a role. A forged binding, or a
message from a session claiming the role, must not change its holder:
§4.4 says a session message is not a binding, and §6 runtime duty 3
changes the current binding only after verifying its signature against
the key of a human authorised to bind that role. G-12 checks a binding's
format and that a signature is present, not that it is valid; G-13
prevents a binding from forking the chain. Stale or replayed role acts
from a superseded session are refused by binding-id fencing (§6 runtime
duties 1 and 2). The current binding and the list of authorised humans
and their keys must be stored where G-7 protects them (§6 runtime duty 4).

ADP-2 does not provide transport security, signing algorithms, key
distribution or protection, or secret storage. Deployments must secure
grant, record, dispatch, and report delivery and storage, verify
signatures against trusted keys where required, and enforce runtime
duties (§6), including expiry, deadlines, protected paths, and actual
effects. A validator alone is not an authorization enforcement
boundary.

Grants and records expose session and issuer identities, approval
references, codebase boundaries, paths, tools, protected locations,
event classes, and signer identities (§4). Dispatches and reports can
also carry sensitive work descriptions, paths, findings, and artifact
references (ADP-1 §§4–5). Operators should restrict access to and
retention of these documents according to their contents.

---

## Recommended span for R2 classes (Informative)

`span` stays a required field with no default (G-9). A default would sign
something the human did not choose. For the two R2 classes, the
recommended choice is:

| Class | Recommended `span` | Why |
|---|---|---|
| `CREATE-PRIVATE` | `session` | A session usually sets up one piece of work and may need a scratch remote more than once. The repository stays private and can be deleted. |
| `ARCHIVE` | `event` | It acts on a codebase that already exists and has value. One codebase, one signature. |

`cycle` is not allowed for R2. A cycle can run for several sessions and
several days, and a private remote created early in it would outlive the
human's view of the work.

---

## Revision Log

| Date       | Change                                          |
|------------|-------------------------------------------------|
| 2026-11-16 | 1.0.0. Initial Draft. ADP-A-002.                |
| 2026-11-16 | 2.0.0. Grant id, paths, globs and overlap       |
|            | defined (§4.1, §4.2); codebase event record and |
|            | validate_record (§4.3, §6); AT-VERIFY and       |
|            | codebase events not inferred (§3); G-10.        |
|            | ADP-A-006, resolves ADP-D-018 to ADP-D-022.     |
| 2026-11-17 | 2.0.1. §3 note: `SOURCE` is not an ADP-1        |
|            | keyword. ADP-A-007.                             |
| 2026-11-29 | 2.1.0. G-11: a dispatch deadline is no later   |
|            | than the grant's expires_at; the runtime       |
|            | enforces it (§6). ADP-A-012.                   |
| 2026-12-01 | 2.2.0. Role binding (§4.4), G-12, G-13,           |
|            | validate_binding and runtime duties for roles     |
|            | (§6). ADP-A-015.                                  |
| 2026-12-02 | 2.2.1. §7 Security Considerations added.          |
|            | Editorial. ADP-A-016.                            |
| 2026-12-04 | 2.2.2. §6 validator count corrected. ADP-A-017.    |
