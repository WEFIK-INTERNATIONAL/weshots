# WeShots — decision record

---

## ADR-0001 — Legal review is milestone zero
**Status:** accepted. **Blocking.**

This product processes biometric data about people who never signed up. A written review of
obligations under India's DPDP Act, and any other market this sells into, happens before the
matcher is built — not alongside it, not after a prototype.

If that review concludes the product is unworkable as specified, **that is a useful outcome**
and far cheaper now than after the matching pipeline exists.

---

## ADR-0002 — Consent is the design, not a checkbox
**Status:** accepted.

A selfie is the opt-in. No selfie, no face data. Galleries are never pre-indexed. Selfies are
deleted after matching. Face representations expire with access. Deletion is self-service and
real. Children are not matched. Declining never locks a guest out.

**These rules cost real functionality. That is the trade, and it is deliberate.**

---

## ADR-0003 — Face matching runs in our own infrastructure
**Status:** accepted.

Sending wedding guests' faces to a third-party vision API makes the consent promise in ADR-0002
depend on another company's retention policy, and we could not honestly make it.

Running detection and embedding ourselves costs more engineering and is the only way the
promise is real.

**Consequence:** if this is revisited for cost reasons, the consent section of the PRD must be
rewritten first, in public, before any code changes.

---

## ADR-0004 — Delivery ships before matching
**Status:** accepted.

Milestone 1 is a branded gallery with no face matching at all. It is useful on its own, it
proves photographers want it, and it de-risks the hard part.

A photographer preferring it to a drive link *before* matching exists is the strongest signal
the product has a market.

---

## ADR-0005 — Precision over recall, enforced in code
**Status:** accepted.

Showing a guest someone else's photos is a privacy incident. Missing a few of their own is a
minor disappointment. The confidence floor is a server-side constant with a documented
rationale, **not a tunable a support conversation can lower.**

---

## ADR-0006 — No cross-event face linking
**Status:** accepted.

Matching is scoped to one event. Nothing is carried between events. No naming, no identity
inference.

This is the line between a photo delivery tool and a face database. Crossing it would make a
better product and a worse business, and it is not crossed.

---

## ADR-0007 — Retention is enforced in three independent places
**Status:** accepted.

Storage lifecycle rules, a scheduled expiry sweep, and access grants with a hard expiry checked
on every read. Application logic will eventually have a bug; retention is the one thing that
must not depend on it being correct.

---

## ADR-0008 — Face data is stored apart from photos
**Status:** accepted.

Embeddings live in their own store with their own, shorter lifecycle. A photo may outlive the
event; a face representation must not.
