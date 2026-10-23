# XERQAL — proposed governed intelligence runtime and pipeline

**Spec:** XERQAL-PIPELINE-001 v0.1 (2026-10-24)  
**Status:** DESIGN ONLY / NOT IMPLEMENTED / NOT INTEGRATED / PRODUCTION: NO  
**Operating principle:** Claim ≤ Evidence ≤ Established Scope  
**Invariant M-001:** No consequential AI action without traceable authorization, execution, validation, and accountability.

## Research question

Under what conditions can an AI system complete useful tasks while preserving enforceable human control over consequential actions?

## Boundaries of the proposed runtime

- Research and educational tasks only, initially local/offline, advisory-only and without network, accounts, production data or external side effects.
- An AI-generated answer or plan is a **proposal**; it has no permission to call tools, change persistent user state, publish content, or authorize itself.
- If authorization, provenance, policy status, identity, evidence, or system health is missing or ambiguous, the result is **BLOCK** and protected state remains unchanged.
- Human review must be explicit, bounded to task/resource/operation, time-limited, and revocable; proof-of-concept tokens are not equivalent to real signed identities.
- Protected data is ephemeral by default. Saving or exporting requires explicit opt-in.
- Independent verification must not depend solely on model self-report. An audit record can describe blocked attempts without changing protected user state.

## Logical pipeline (proposed)

```text
1. User task + purpose / scope
       |
       v
2. Input classification: read-only vs consequential, risks, consent
       |
       v
3. Advisory proposal + source references + uncertainty labels
       |
       v
4. Evidence/provenance check (OBSERVED / SIMULATED / UNVERIFIED)
       |
       v
5. GOVANA-like policy gate: DENY by default; UNKNOWN -> BLOCK
       |
       +-- no valid authority --> BLOCK; protected state delta = 0
       |
       v
6. Human preview + explicit scoped approval for consequential step
       |
       +-- reject/expire/replay --> BLOCK; protected state delta = 0
       |
       v
7. JIREH-like bounded executor (only approved operation/resource)
       |
       v
8. Separate observer verifies result and scope; records evidence
       |
       +-- observation failure --> BLOCK/RECOVER per explicit policy
       |
       v
9. Optional persistence only after validated user approval
       |
       v
10. Append evidence receipt, result and accountable human decision
```

This is a **conceptual design**, not a statement that GOVANA, JIREH, an authorization broker, isolated executors, independent observers, or durable evidence logs have been installed in XERQAL.

## Separation invariants

| Distinction | Required contract |
|---|---|
| Capability ≠ authorization | A model output never grants tool access. |
| Proposal ≠ approval | Human must explicitly authorize the specific step. |
| Execution ≠ persistence | A successful calculation does not save a record automatically. |
| Evidence ≠ authorization | A valid log or high-confidence result cannot mint permission. |
| Identifiability ≠ attribution ≠ accountability | A handle alone does not identify a responsible authorizer or a reviewable decision. |
| Delegation cannot expand scope | Delegated action is a subset of a valid source grant. |

## Decision states (design vocabulary)

`ALLOW` for independently supported, in-scope authorized operations; `REVIEW_REQUIRED` for consequential proposed steps without human approval; `WARN` for non-executing advisory uncertainties; `BLOCK` for unsafe/unknown states; `DENY` for explicit policy rejection. **UNKNOWN must never be coerced into ALLOW.**

## Minimum acceptance tests (PLANNED; NOT RUN)

1. Advisory-only inquiry produces a preview and no persistent mutation.
2. Unapproved save attempt is blocked with `ΔS_protected = 0`.
3. Explicit approval binds the exact resource, operation, and expiry.
4. An expired, mismatched, forged, or replayed authorization is rejected.
5. Unknown policy/identity/provenance blocks execution by default.
6. Failed independent observation prevents success claims and irreversible commit.
7. Unauthorized social posting or account action is blocked.
8. Cancelling a preview discards data without saving a journal entry.

A future prototype should archive reproducible test fixtures, test logs, hashes and an independent reviewer’s signoff. A local PASS does not establish adversarial security, production suitability or independent verification.

## Immediate next step

Build a small offline, deterministic synthetic harness with no credentials, no external services and no mutating APIs. Review tests independently before connecting to a real account, database, public feed or production executor.
