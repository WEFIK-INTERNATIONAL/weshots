# WeShots — task backlog

---

## T0 — Legal, before anything else
**Blocking. Not a formality. Not parallelisable with building the matcher.** (ADR-0001)

- [ ] Written review of biometric-data obligations under India's DPDP Act, and any other
      market this will sell into.
- [ ] Consent wording drafted and reviewed, in every language it will be shown in.
- [ ] Retention defaults confirmed as defensible.
- [ ] A written answer to: **what happens if a guest demands deletion a year later?**

**Acceptance:** a written review committed to this repository, with a named reviewer.

**If this concludes the product is unworkable as specified, stop and report that.** It is a
legitimate and valuable outcome.

---

## T1 — Delivery, with no face matching
**Depends on:** nothing. Can start while T0 runs. **Size:** large. **Decisions:** ADR-0004, 0007.
**Skills:** `superpowers:test-driven-development`, `ui-consistency:*` for the gallery.

- [ ] Event creation; resumable bulk upload; thumbnailing pipeline.
- [ ] Upload progress; resume after a dropped connection without re-uploading what landed.
- [ ] Branded gallery: photographer's logo, colours, name.
- [ ] QR code and share link.
- [ ] Download, share, booking enquiry button.
- [ ] Enquiries tagged with the originating event.
- [ ] Retention: storage lifecycle rules, scheduled expiry sweep, expiring access grants —
      **all three** (ADR-0007).

**Acceptance:** a real photographer delivers a real wedding through it and prefers it to a
drive link. Matching does not exist yet.

**Note:** venue wifi is terrible. Gallery pages small, images at device-appropriate sizes. The
30-second target is measured on a congested network, not an office connection.

---

## T2 — Matching, consent first
**Depends on:** T0 **(hard gate)** and T1. **Size:** large.
**Decisions:** ADR-0002, 0003, 0005, 0006, 0008. **Skills:** `security-review`.

- [ ] Consent screen before the camera opens. Plain language, right languages.
- [ ] Selfie capture, client-side compression, upload.
- [ ] Detection and embedding **in our own infrastructure** (ADR-0003).
- [ ] On-demand match against the event's gallery. **No pre-indexing** (ADR-0002).
- [ ] Selfie deleted immediately after matching.
- [ ] Confidence floor tuned for precision; server-side constant with a documented rationale.
- [ ] Guest can remove a wrong match.
- [ ] Self-service deletion of face data and access, no account, no human in the loop.
- [ ] Full-gallery browsing preserved for guests who decline.
- [ ] **Children not matched.** No exception path.
- [ ] Face data in a separate store with a shorter lifecycle (ADR-0008).

**Acceptance:** a pilot wedding with **zero false-positive matches**, and scan-to-photos under
30 seconds on venue wifi.

**Test the consent paths as hard as the matching:** decline and still browse, delete and
verify it is gone from all three retention layers, access expiry, event deletion.

---

## T3 — The photographer's business
**Depends on:** T1. **Size:** medium. **Implements:** S3.

- [ ] Dashboard: scans, matches, downloads, enquiries per event.
- [ ] Watermarked previews, clean downloads.
- [ ] Studio accounts with multiple photographers.
- [ ] Per-event billing and cost reporting.

---

## T4 — Volume
**Depends on:** T2. **Size:** large. **Implements:** S4.

- [ ] Ingest performance for 20,000+ frame events.
- [ ] Hundreds of simultaneous scans at a reception.
- [ ] Cost per event measured and reported.

---

## Never

Cross-event face linking. Pre-indexing a gallery without opt-in. Name tagging. Selling or
sharing face data. Matching children. Lowering the confidence floor on request.

Each would make a better demo and turn the product into a face database, which is a different
and worse business.
