# ADR-0012: Proposals are versioned and edited only by the Talent; acceptance is version-checked and creates a separate, immutable agreement

- Status: Proposed
- Date: 2026-12-22
- Related: ADR-0005 (authentication), ADR-0008 (persistence convention), ADR-0010 (scheduled jobs), ADR-0011, ADR-0013, FR-42 to FR-46, NFR-14, NFR-82 to NFR-86

## Context

Negotiation between a Talent and a Poster happens offline (WhatsApp, calls). GigWork's job is to capture the final terms and the Poster's acceptance as a record both sides can rely on (ADR-0011). Two failures must be impossible:

1. **Accepting terms you didn't see:** the Poster opens the link, the Talent changes the price, the Poster taps Accept.
2. **Terms changing after acceptance:** any code path that can edit an agreement makes "what we agreed" meaningless as evidence.

The Poster may not have an account yet; they usually arrive from a link sent on WhatsApp or Instagram.

## Options considered

### Records

1. **One table with a status column** (a proposal becomes an agreement in place)
   - Pro: simple.
   - Con: immutability depends on every code path remembering not to update the accepted row.
2. **Separate proposal and agreement records**; the agreement is a copy written once, at acceptance
   - Pro: there is no update path for agreement terms at all.

### Who edits a sent proposal

1. **Only the Talent; the Poster accepts or declines**
   - Pro: matches how negotiation actually happens (offline); few states and screens.
2. **Both sides, with counter-offers**
   - Con: doubles the states and screens; Posters are unlikely to use it.

### How the Poster proves who they are

1. **A separate guest verification just for acceptance**
   - Con: a second identity system next to Identity.
2. **Sign in or sign up through the existing OTP login (ADR-0005)**
   - Pro: reuses tested code and its limits; accepted agreements belong to a Poster account, so both sides can see them later.

## Decision

- **Separate records:** `proposal` and `proposal_version` (mutable until accepted) and `agreement` (written once). Agreement terms are never updated.
- **Proposal states:** `DRAFT → SENT → ACCEPTED | DECLINED | EXPIRED | WITHDRAWN`.
  - Only the Talent edits. Every edit after `SENT` creates a new version (version numbers only increase).
  - `WITHDRAWN`: the Talent cancels a sent, unaccepted proposal.
  - **Expiry:** 7 days after sending by default, configurable per proposal; for on-site work never later than the start time. Expiry is a sweep job (ADR-0010).
- **Acceptance:**
  - The Poster opens the link, signs in or signs up with OTP (ADR-0005) **with the mobile number or email address the proposal was addressed to**, and accepts **the version shown**. A forwarded link can be read but not accepted by anyone else, so the acceptance record always names the intended Poster. The request carries that version number and an idempotency key; if a newer version exists, it is refused with a conflict and the new version is shown.
  - In **one transaction**: the agreement is created with a copy of the accepted terms and a SHA-256 hash of them (ADR-0013); the acceptance record is written; the proposal becomes `ACCEPTED`; for on-site work, the Talent's time is reserved with the same no-overlap guarantee as hires (NFR-14). The conditional writes follow ADR-0008 (single native statements for invariant-enforcing writes).
  - Concurrent accepts of the same proposal create exactly one agreement.
- **Agreement states:** `ACTIVE → COMPLETED | CANCELLED | SUPERSEDED`.
  - **Completed** when either side marks it done, or automatically 3 days (configurable) after the work's end if neither acts (sweep job).
  - **Cancelled** by either side, recording who, when and an optional reason; the reservation is released. Consequences follow the agreement's own cancellation terms: GigWork records them and doesn't enforce them (no payments in the app).
  - **Superseded**: see ADR-0013.
  - There is **no disputed state**: GigWork is a record, not a mediator. This is revisited only if in-app advances are introduced.
- Every transition is checked in the domain layer, idempotent, and recorded as an audit event (who, when, from, to).

## Consequences

**What gets easier**

- A Poster can never be bound to terms that changed after they opened the link.
- Agreements are immutable by construction, not by discipline.
- No second identity system; the Poster's OTP limits and session rules already exist.

**What gets harder**

- Posters must sign in to accept, which adds a step for a first-time Poster. Mitigated by OTP login being one code.
- Identity's Indian-mobile rule (NFR-37, FR-3) blocks international Posters until email-only accounts are allowed (open question in the PRD).
- The accept transaction spans Agreements and Availability, like the hire transaction spans Gigs, Availability and Hiring.

**What would make us revisit this decision**

- Posters dropping off at sign-in → consider a verified one-time acceptance without an account.
- Real demand for in-app counter-offers.
