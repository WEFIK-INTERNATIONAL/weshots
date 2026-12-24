# WeShots — product requirements

Version 0.1. Owner: WEFIK. Status: planning, no code. **Gated on a legal review.**

## 1. Problem

Two problems, one mechanism.

**For the guest:** they appear in maybe forty of ten thousand photos and have no way to find
them. A drive link with ten thousand files is a link nobody opens.

**For the photographer:** every one of those five hundred guests is someone planning a function
of their own, and a shared drive link is a dead end — no branding, no attribution, no way to get
in touch. The gallery is the best lead source a wedding photographer will ever have and almost
all of them throw it away.

## 2. Who it is for

Wedding and event photographers and studios shooting 1,000+ frames per event, currently
delivering by drive link and getting no attribution or leads from it.

## 3. The flow

```
Photographer                      Guest at the venue
─────────────                     ──────────────────
Creates event                     Scans QR
Uploads gallery          ───►     Sees: what this does, what is kept, how long
Gets QR + link                    Takes a selfie   (= opt-in)
                                  Matched photos appear
                                  Downloads / shares
                                  "Book this photographer"  ───►  enquiry
```

## 4. User stories with acceptance criteria

### S1 — Delivery, with no face matching at all
> As a photographer, I want to deliver a branded gallery instead of a drive link.

Useful on its own, and it de-risks everything after it.

- [ ] Event creation, resumable bulk upload, thumbnailing.
- [ ] Progress the photographer can watch; resume after a dropped connection without
      re-uploading what landed.
- [ ] Branded gallery: logo, colours, name.
- [ ] QR code and share link.
- [ ] Download, share, and one clear booking button — not an interstitial.
- [ ] Enquiries tagged with the originating event, so the photographer knows which wedding
      produced which lead.
- [ ] Retention enforced by storage lifecycle rules, an expiry sweep, and expiring grants.

**Exit:** a real photographer delivers a real wedding through it and prefers it to a drive
link — **before matching exists at all.**

### S2 — Matching, consent first
> As a guest, I want my photos without scrolling ten thousand frames.

- [ ] Consent screen **before the camera opens**, plain language, right languages.
- [ ] Selfie capture, compressed client-side, uploaded.
- [ ] Detection and embedding **in our own infrastructure**.
- [ ] On-demand match against the event's gallery. **No pre-indexing.**
- [ ] Selfie deleted immediately after matching.
- [ ] Confidence floor tuned for precision; guest can remove a wrong match.
- [ ] Self-service deletion of face data and access, from the gallery page, no human involved.
- [ ] Full-gallery browsing preserved for guests who decline.
- [ ] Children not matched.

**Exit:** a pilot wedding with **zero false-positive matches**, and scan-to-photos under 30
seconds on venue wifi.

### S3 — The photographer's business
- [ ] Dashboard: scans, matches, downloads, enquiries per event.
- [ ] Watermarked previews, clean downloads.
- [ ] Studio accounts with multiple photographers.
- [ ] Per-event billing and cost reporting.

### S4 — Volume
- [ ] Ingest for 20,000+ frame events.
- [ ] Hundreds of simultaneous scans at a reception.
- [ ] Cost per event measured and reported.

## 5. Consent model

Normative. Restated in `CLAUDE.md` and ADR-0002 because it governs everything.

1. No processing without a selfie opt-in. Galleries are never pre-indexed.
2. The selfie is deleted after matching.
3. Face representations live only as long as access; default 30 days post-event.
4. Consent before the camera, in plain language, in the guest's language.
5. Self-service deletion, no account, no human.
6. Declining never locks a guest out.
7. Children are not matched.
8. Deletion is real deletion.

## 6. Matching rules

- **Precision over recall, hard.** A false positive is a privacy incident; a false negative is
  a disappointment.
- Confidence floor below which a photo is not shown.
- A guest can remove a photo from their own set — both a fix and the signal that the floor is
  set wrong.
- Group photos a guest is in are shown; they contain other people, which is what the
  photographer would have shared anyway.
- **No identity inference, no naming, no cross-event linking.**

## 7. Out of scope

Full client delivery (contracts, invoices, proofing, print ordering), editing, culling,
long-term archival.

## 8. Success measures

| Measure | Target |
|---|---|
| QR scan → own photos | Under 30 seconds on venue wifi |
| **False-positive matches** | **Effectively zero. Each one is an incident with a post-mortem** |
| Share of guests at a pilot wedding who scan | The number that says whether there is a market |
| Booking enquiries traceable to a gallery | At least one at the pilot event |

## 9. Pricing

Per event, scaled by gallery size — it matches how photographers think about a shoot and how
our costs behave. A studio subscription is the obvious second tier.

Cost drivers: storage, image processing, face matching per scan, download bandwidth. All scale
with guest count, which the photographer cannot predict. Model before pricing.

## 10. Open questions

1. **Legal review of biometric handling under India's DPDP Act and any other target market.
   Blocking — before a line of matching code.**
2. Which detection and embedding models, self-hosted, at what cost per scan?
3. Is on-demand matching fast enough for 30 seconds? If not, the answer is better engineering,
   **not pre-indexing.**
4. Default retention window: 30 days proposed. What do photographers actually need?
