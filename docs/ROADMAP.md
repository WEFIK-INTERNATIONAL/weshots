# WeShots — Roadmap

## Milestone 0 — Legal, before anything else

Not a formality and not parallelisable with building the matcher.

- [ ] Written review of biometric-data obligations under India's DPDP Act, and any other
      market this will sell into.
- [ ] Consent wording drafted and reviewed, in every language it will be shown in.
- [ ] Retention defaults confirmed as defensible.
- [ ] A written answer to: what happens if a guest demands deletion a year later?

If this milestone produces an answer that makes the product unworkable as specified, that is
a useful outcome and far cheaper now than after the matcher is built.

## Milestone 1 — Delivery without any face matching

A genuinely useful product on its own, and it de-risks everything else.

- [ ] Event creation, resumable bulk upload, thumbnailing.
- [ ] Branded gallery: photographer's logo, colours, name.
- [ ] QR code and share link.
- [ ] Download, share, booking enquiry button.
- [ ] Enquiries tagged with the originating event.
- [ ] Retention: storage lifecycle rules, expiry sweep, expiring access grants.

**Exit:** a real photographer delivers a real wedding through it and prefers it to a drive
link — before matching exists at all.

## Milestone 2 — Matching, consent first

- [ ] Consent screen before the camera opens. Plain language, right languages.
- [ ] Selfie capture, client-side compression, upload.
- [ ] Detection and embedding in our own infrastructure.
- [ ] On-demand match against the event's gallery.
- [ ] Selfie deleted immediately after matching.
- [ ] Confidence floor tuned for precision. Guest can remove a wrong match.
- [ ] Self-service deletion of face data and access from the gallery page.
- [ ] Full-gallery browsing preserved for guests who decline.

**Exit:** a pilot wedding runs it with zero false-positive matches, and scan-to-photos under
30 seconds on venue wifi.

## Milestone 3 — The photographer's business

- [ ] Dashboard: scans, matches, downloads, enquiries per event.
- [ ] Watermarked previews, clean downloads.
- [ ] Studio accounts with multiple photographers.
- [ ] Per-event billing and cost reporting.

## Milestone 4 — Volume

- [ ] Ingest performance for 20,000+ frame events.
- [ ] Concurrent guest load: hundreds of simultaneous scans at a reception.
- [ ] Cost per event measured and reported.

## Never

Cross-event face linking. Pre-indexing every face in a gallery without opt-in. Name tagging.
Selling or sharing face data. Matching children. Each of these would make a better demo and
turn the product into a face database, which is a different and worse business.
