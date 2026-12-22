# ADR-0014: Posters start with a public enquiry form per Talent, without login; verification happens at acceptance

- Status: Proposed
- Date: 2026-12-22
- Related: ADR-0005 (authentication), ADR-0011, ADR-0012, FR-37 to FR-41, NFR-40, NFR-87

## Context

Artists already ask the people booking them to fill in a Google Form or Jotform linked from their Instagram bio. One real example (a hand-painted banner artist) asks for: pickup or shipping, contact method and social handle, event date, size options, a free-text "vision", reference images, "how did you hear about us", and shows the artist's policies (deposit, mockup approval, rush fee for under 7 days' notice, all sales final) before submitting. It also has a hidden field that bots fill in.

What this shows:

- The enquiry is where the artist's relationship with a Poster starts, and the link already lives in their bio.
- Artists state their policies at enquiry time, before any price is agreed.
- Posters arrive from Instagram; many prefer a social handle to a phone number, and some are abroad.
- Fields are category-specific (sizes, number of people for makeup, guest count).

A form that only collects text is easy to replace with a Google Form. GigWork's form has to do something a generic form can't.

## Options considered

### Verification at enquiry

1. **OTP before submitting an enquiry**
   - Pro: less spam; a verified Poster from the start.
   - Con: friction at the very first step, for people arriving from a bio link; blocks Posters with no Indian mobile (NFR-37).
2. **No login at enquiry; a honeypot field, rate limits, and OTP only at acceptance (ADR-0012)**
   - Pro: as easy as the Google Form it replaces; verification happens where proof matters.
   - Con: some junk enquiries reach the Talent's inbox.

### Form fields

1. **A full form builder**
   - Con: a large project of its own; most needs are covered by defaults.
2. **Default fields per category, which the Talent can switch off, plus a few custom questions of fixed types**
   - Pro: covers the real examples with a small, testable model.

## Decision

- **Every active Talent profile has a public enquiry form** at a shareable link. Visitors submit without logging in.
- **Fields:** defaults per category (for example date and time, locality, event type, number of people, budget, a description, reference image links), which the Talent can switch off, plus up to 5 custom questions of fixed types: short text, long text, single choice, number. The Poster gives a name, a preferred contact method and at least one way to reach them (mobile, email or a social handle). Locations follow NFR-35: a locality or map point, never a street address.
- **Things a generic form can't do:**
  - **Availability:** if the requested time overlaps one of the Talent's active bookings, the form says the Talent isn't available then, without saying why.
  - **Notice:** the Talent sets a minimum notice; a shorter request is marked as a rush request for both sides.
  - **Policies:** the Talent's default policies (advance, cancellation, delivery, other notes) are shown on the form, and the Poster ticks that they have read them. The same policies prefill every proposal.
  - **One click to a proposal:** an enquiry converts into a draft proposal with its details filled in.
- **Enquiry states:** `NEW → RESPONDED → CONVERTED | DECLINED | ARCHIVED`. Enquiries for a time that has passed are archived by a sweep job (ADR-0010). The proposal records the enquiry it came from.
- **Abuse protection without login:** a honeypot field (a hidden input; a submission that fills it is accepted silently and dropped), rate limits per IP address and per contact (NFR-87), and a cap per Talent per day. CAPTCHA only if these prove insufficient.
- **Consent:** submitting an enquiry shares the contact details the Poster typed with that Talent only, for replying. This is the Poster's own choice, separate from the gig reveal flow (FR-26).
- The Talent is told about new enquiries in the in-app inbox (and email where verified); WhatsApp comes later.

## Consequences

**What gets easier**

- The artist replaces a tool they already use, rather than adopting a new habit.
- Proposals start pre-filled, so the artist's main action becomes reviewing, not typing.
- Posters abroad can enquire; only acceptance needs an account.

**What gets harder**

- An unauthenticated write endpoint, so rate limiting and abuse tests matter from day one.
- Whether busy blocks (private, FR-7) should also make the form show "not available" is open: it helps the artist but reveals that a block exists.
- Image uploads are deferred: Phase 2 takes reference image links; uploads need storage and scanning.

**What would make us revisit this decision**

- Spam volume that the honeypot and limits don't control → CAPTCHA or OTP at enquiry.
- Artists needing question types the fixed set doesn't cover.
