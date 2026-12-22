# ADR-0013: Agreements change only through a superseding proposal, and are kept as an evidence-grade record

- Status: Proposed
- Date: 2026-12-22
- Related: ADR-0003 (data ownership), ADR-0011, ADR-0012, FR-45, FR-46, FR-47, NFR-84, NFR-86

## Context

After an agreement exists, terms sometimes change: a new date, extra hours. In practice those changes are agreed directly between Talent and Poster, not inside an app. GigWork's job is to hold the **record**: proof that specific terms were accepted by a specific person at a specific time. If something goes wrong, the two sides resolve it themselves, using that record. GigWork does not mediate.

Because the record is the product, its quality matters more than workflow features: it must be hard to alter, easy to verify, and available to both sides even outside GigWork.

## Options considered

### Changing an agreement

1. **An amendment workflow** (change requests with their own states, a Poster "request a change" button)
   - Con: changes are negotiated offline anyway; a second negotiation flow nobody uses.
2. **Change records only**, applied on top of the original
   - Con: current terms must be rebuilt by replaying changes, which complicates every read and the PDF.
3. **A revised proposal that, once accepted, supersedes the agreement**
   - Pro: one flow (proposal → accept) covers both new bookings and changes; each version has its own acceptance, time and hash.

### Protecting the record

1. **Application rules only**
   - Con: one wrong repository method or migration breaks immutability.
2. **Database permissions as well**
   - Pro: the guarantee holds even against application bugs and AI-written code.

## Decision

- **No amendment entity.** To change terms, the Talent sends a revised proposal linked to the agreement. If the Poster accepts it, in one transaction a new agreement is created and the old one becomes `SUPERSEDED`, linked both ways. If the Poster declines or it expires, the original stays `ACTIVE`, unchanged.
- **At most one open revised proposal per agreement**, enforced by a partial unique index.
- **Cancelling is not a change**: it is a separate action (ADR-0012).
- **The record of proof:**
  1. **Acceptance record** stored with the agreement: the Poster's account, the verified channel used (mobile or email), server time (UTC), IP address, user agent, and the proposal version accepted.
  2. **Hash:** SHA-256 over a canonical serialisation of the accepted terms, stored with the agreement and printed on its PDF, so anyone can check that a copy hasn't been altered.
  3. **Copies for both sides:** a PDF with the terms, the hash and the acceptance details is sent to both at acceptance, so the proof doesn't depend on GigWork existing later.
  4. **Append-only:** the core's database user has no UPDATE or DELETE on agreement terms or on acceptance records; only status changes go through one narrow, audited path. Enforced with database permissions as well as in code.
  5. **History is kept:** superseded agreements are never deleted.

## Consequences

**What gets easier**

- Much less to build than an amendment workflow.
- Each change carries its own evidence; the chain of agreements shows how terms evolved.
- No dispute handling, moderation staff or dispute policy.

**What gets harder**

- Database permissions per table and column need their own migration and a test that proves the core's user can't change terms.
- **Retention vs erasure:** FR-3a erases personal data 30 days after account deletion, but the agreement is evidence for the other side. How long agreements are kept, and what is anonymised, is an open question for the PRD and the DPDP review.
- Before real use, a lawyer should review the agreement template and what the acceptance record must capture.

**What would make us revisit this decision**

- In-app advances, which would require GigWork to decide claims (a dispute process, and probably a disputed state).
- Legal advice that the acceptance record needs more (for example a typed name or an e-signature).
