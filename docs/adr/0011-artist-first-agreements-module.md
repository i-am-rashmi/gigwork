# ADR-0011: GigWork becomes artist-first, with a new Agreements module for enquiries, proposals and agreements

- Status: Proposed
- Date: 2026-12-22
- Related: ADR-0001 (architecture style), ADR-0003 (data ownership), ADR-0004 (module boundaries), ADR-0012, ADR-0013, ADR-0014, FR-37 to FR-48, Phases

## Context

GigWork was designed Poster-first: a Poster publishes a gig, Talent apply, the Poster shortlists and hires (FR-13 to FR-32). Phase 1 of that loop is built through the walking skeleton.

Looking at how artists actually work changed the priority:

- Most bookings start outside any marketplace: an Instagram DM, a WhatsApp message, a referral. Many artists already put an enquiry form (Google Forms, Jotform) in their Instagram bio.
- Price, date and scope are negotiated on WhatsApp, and the agreed terms then exist only in a chat. When a Poster cancels late or a Talent doesn't show up, neither side has a clear record of what was agreed.
- A marketplace only helps once there are many Posters on it (cold start). A tool that helps an artist with the Posters they already have helps from the first artist.

The product goal becomes: **an artist wants to reply "book me on GigWork" because it gives them a confirmed, provable booking**. That needs a flow that starts from the artist's own enquiries and ends in an accepted agreement, and that works with no gig at all.

The glossary already uses **booking** for the time a confirmed hire reserves (`availability.booking`), so the new concepts need other names.

## Options considered

### Where the new flow lives

1. **Inside the Hiring module**, extending a hire into an agreement
   - Pro: reuses the hire's confirm-in-one-transaction pattern (flow 7).
   - Con: every hire belongs to a gig and an application. A direct booking would need a fake gig and application, and the module's language (shortlist, application) does not fit enquiries.
2. **A new module, `agreements`, that does not depend on Gigs**
   - Pro: direct bookings need no gig; the module's boundary is "everything from first contact to agreed terms"; Gigs and Hiring stay unchanged and become a discovery path that can later hand over to it.
   - Con: one more module and schema; Availability must accept a reservation that has no gig (data model change, to be designed).
3. **Separate `enquiries` and `agreements` modules**
   - Pro: smaller modules.
   - Con: enquiries mostly exist to become proposals; splitting them adds an API and events between two modules that always change together.

### What the artist sets up first

1. **Packages (a rate card) before first use**
   - Con: most artists price bespoke deals on WhatsApp; a setup step before any value is where they would stop.
2. **Proposal first, with "save as template"**
   - Pro: the first action is the one the artist needs right now ("record the booking I just agreed"); templates appear naturally from real proposals.

## Decision

- **GigWork is artist-first.** The primary flow is: a Poster sends an **enquiry** through a Talent's enquiry form → the two talk offline → the Talent sends a **proposal** → the Poster accepts it → it becomes an **agreement**, the record of what both agreed.
- **A new core module, `agreements`** (schema `agreements`), owns enquiries, enquiry form settings, default policies, proposals and their versions, proposal templates and agreements. It follows ADR-0003 and ADR-0004: other modules use only its public API and events.
- **Poster** now means anyone hiring Talent, whether by publishing a gig or by booking a Talent directly. There is still one account type and two roles (glossary).
- **Templates, not packages.** Any proposal can be saved as a template. A template keeps only reusable terms (price, inclusions, policies) and drops the Poster, dates and location. Using a template copies it into a new draft; there is no live link, so editing a template never changes a sent proposal or an agreement.
- **The gig flow is parked.** Posting gigs, applying, shortlisting, contact consent and hiring stay as built and keep working, but get no new work. The flow has more rules than artists or Posters need, so it will be redesigned and simplified later, most likely so that a gig also ends in a proposal and an agreement, giving GigWork one way to book an artist.
- **Phases are re-ordered** (PRD, Phases): the Agreements flow for on-site work comes next; commissions follow; matching, notifications and search come after; AI gig drafting moves to the AI phase.

## Consequences

**What gets easier**

- Artists get value with the Posters they already have, before GigWork has any Posters of its own.
- A direct booking never needs a fake gig.
- The resume story gains a distinctive domain: immutable records, version-checked acceptance and an evidence trail, on top of the existing hire concurrency work.

**What gets harder**

- Availability must reserve time for an agreement as well as for a hire, under the same no-overlap guarantee (NFR-14). This changes `availability.booking` and is designed separately in the data model.
- Two ways to reach a confirmed booking (hire and agreement) exist side by side until the gig flow is redesigned. In the meantime a booking records which one reserved it (data model).
- The matching and notifications work (the Java vs Go benchmark) moves later.

**What would make us revisit this decision**

- Artist interviews showing that enquiries and written agreements are not a real pain point, or that artists will not send a link to their Posters.
- Posters on the gig path becoming the main source of bookings, which would favour building the hire → agreement connection first.
