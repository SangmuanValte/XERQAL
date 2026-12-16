# Agency and Principalship: A Governance Distinction

**Artifact ID:** XERQAL-RESEARCH-AGENCY-PRINCIPALSHIP-001  
**Status:** PROPOSED / FROZEN / NOT RATIFIED  
**Research state:** Conceptual distinction; not an established legal or scientific classification  
**Production:** NO  
**Effective freeze date:** 2026-12-16  
**Authority:** Human-authored research statement; no autonomous authority is conferred

## 1. Core statement

> **Agency is a capability. Principalship is an authority-and-accountability relationship.**

An agent may be capable of acting, planning, using tools, or pursuing delegated objectives. Those capabilities do not, by themselves, make the agent the principal on whose behalf it acts, establish permission to act, or determine who is accountable for the consequences.

The distinction is between the capacity to act and the standing to direct, authorize, and answer for action.

## 2. Working definitions

### Agency

**Agency** is the capacity of an entity or system to initiate or perform actions in pursuit of objectives. In an AI system, this may include planning, tool use, adaptation, task execution, and interaction with an environment.

Agency describes a capability. It does not independently establish legitimacy, permission, ownership of objectives, or accountability.

### Principalship

**Principalship** is an authority-and-accountability relationship in which a principal has recognized standing in relation to objectives and decisions, and is answerable for the responsibilities assigned to that role.

This is a governance definition for this research artifact, not a claim that an AI system possesses legal personhood, moral agency, or independent principal status.

### Authority

**Authority** is the recognized permission or standing to make a specified decision or direct a specified action within a defined scope.

### Accountability

**Accountability** is the obligation of an identified person or institution to explain, justify, review, and answer for decisions and their consequences.

## 3. Distinctions that must remain separate

| Concept | Meaning | What it does not establish |
|---|---|---|
| Capability | What a system can do | Permission to do it |
| Agency | Capacity to act toward objectives | Principalship or accountability |
| Authority | What an actor is permitted to decide or direct | That an action has occurred |
| Authorization | A valid, scoped decision permitting an action | Successful execution |
| Execution | An action being carried out | Verified success |
| Accountability | Who must answer for a decision or outcome | That the outcome was correct |

**Invariants:**

- AGENCY ≠ PRINCIPALSHIP
- CAPABILITY ≠ PERMISSION
- CAPABILITY ≠ AUTHORITY
- AUTHORIZATION ≠ EXECUTION
- EXECUTION ≠ VERIFIED_SUCCESS
- AUTONOMY ≠ LEGITIMACY
- DELEGATION ≠ TRANSFER_OF_ALL_ACCOUNTABILITY

## 4. Governance implications

1. **Name the principal.** A system acting on behalf of another must have an identifiable principal or accountable institution for the delegated scope.
2. **Define the mandate.** Objectives, boundaries, permitted actions, prohibited actions, and escalation conditions must be explicit.
3. **Separate proposal from authorization.** An AI-generated recommendation is not an authorization.
4. **Enforce scope at the action boundary.** A system's ability to invoke a tool must not be treated as evidence that the invocation is permitted.
5. **Preserve human accountability.** Delegating operational work does not automatically discharge the responsibilities of the humans or institutions governing that work.
6. **Verify independently.** Execution records and system assertions are evidence to examine, not self-authenticating proof of success.
7. **Hold under uncertainty.** Missing, conflicting, or insufficient evidence must not be silently converted into permission.

## 5. Generality and governance

> **The more general the capability, the more explicit the governance must become.**

This is a proposed governance principle, not a mathematically proven law or a quantified empirical relationship.

As the range of possible actions, tools, environments, or affected parties expands, governance should make the following increasingly explicit:

- the principal and accountable human or institution;
- the objectives and delegated mandate;
- the boundaries of authority and permission;
- the conditions for approval, refusal, and escalation;
- the enforcement mechanism at the point of action;
- the evidence required for independent verification.

Generality increases the need to specify scope; it does not create authority.

## 6. Application to AI systems

An AI system may act as an agent within a bounded delegation. Its planning ability, apparent initiative, or successful task completion does not establish that it is entitled to set its own ends or act as an independent principal.

A governance-first design therefore distinguishes:

MODEL → PROPOSAL → GOVERNANCE → AUTHORIZATION → ENFORCEMENT → EXECUTION → OBSERVATION → VERIFICATION → EVIDENCE

The model may propose. Governance evaluates. A named, authorized human or institution remains accountable for consequential decisions. Enforcement constrains execution to the authorized scope. Independent verification examines the resulting evidence.

## 7. Limits and open questions

This artifact does not settle:

- the legal meaning of principal, agent, agency, or fiduciary responsibility in any jurisdiction;
- whether or when an AI system could qualify as a legal person or principal under future law;
- how accountability should be allocated across developers, deployers, operators, institutions, and users in every context;
- whether the proposed generality-governance principle has a measurable functional form.

Those questions require separate legal, empirical, technical, and institutional analysis.

## 8. Status and change control

**FROZEN** means the wording of this proposed research artifact is fixed at this revision for reference and review.

It does **not** mean ratified, legally authoritative, empirically established, production-ready, or approved for execution. Any substantive revision should create a new version and preserve this revision as historical evidence.

**Current disposition:**

- STATUS = PROPOSED / FROZEN / NOT RATIFIED
- RATIFICATION = NONE
- PRODUCTION = NO
- EXECUTION_AUTHORIZATION = NONE
- UNKNOWN ⇒ HOLD

---

**Closing statement**

An agent's ability to act does not make it the principal. A delegated capability does not grant itself authority. Responsibility must remain traceable to the humans and institutions that authorize, govern, and deploy consequential action.
