# WeShots — Product specification

Status: draft for review. Nothing here is built.

## 1. The flow

```
Photographer                      Guest at the venue
─────────────                     ──────────────────
Creates event                     Scans QR
Uploads gallery          ───►     Sees: what this does, what is kept, for how long
Gets QR + link                    Takes a selfie  (= opt-in)
                                  Matched photos appear
                                  Downloads / shares
                                  "Book this photographer"  ───►  enquiry
```

## 2. Consent model — normative

These are requirements, not guidance.

1. No face in the gallery is processed for matching until a guest opts in with a selfie. The
   gallery is stored as images; it is not pre-indexed into face data.
2. The selfie itself is deleted once matching is complete. It is never stored as a photo.
3. The derived face representation is retained only for the life of the guest's access
   (default 30 days after the event, photographer-configurable to a maximum) and is deleted
   when access ends or when the guest asks, whichever is first.
4. Consent text appears before the camera opens, in plain language, in the guest's language,
   and names: what is computed, where it is stored, how long, and how to delete it.
5. A guest can delete their face data and their gallery access themselves, from the gallery,
   with no human in the loop and no account needed.
6. Declining does not lock a guest out — the full gallery remains browsable.
7. Children are not matched. No exception path in the product.
8. Event data, including everything derived, is deleted on event deletion and on a default
   retention expiry. Deletion is real.

### What this rules out
A "we indexed everyone, search by name" experience. It would be a better demo. It also means
processing biometrics for hundreds of people who were never asked, and we are not doing it.

## 3. Matching

- Accuracy target is biased hard towards **precision over recall**. Showing a guest someone
  else's photos is a privacy incident. Missing a few of their own is a minor disappointment.
- A confidence floor, below which a photo is not shown. Tuned for precision.
- Guests can remove a photo from their own set if the match is wrong — this is both a fix and
  the signal that tells us the floor is set wrong.
- Group photos: a guest sees group photos they are in. Those contain other people, which is
  normal for a wedding gallery and is what the photographer would have shared anyway.
- No identity inference, no naming, no linking a face across different events. Matching is
  scoped to one event and nothing is carried between them. **This is the line between a photo
  delivery tool and a face database, and it is not crossed.**

## 4. The gallery as a lead source

This is the photographer's reason to buy, so it has to be genuinely good:

- Photographer's logo, colours and name.
- A clear, non-obnoxious way to get in touch — one button, not an interstitial.
- Enquiries carry the event they came from, so the photographer knows which wedding produced
  which lead.
- Optional: a discreet watermark on previews, clean files on download.
- Share links for a guest's own set, so guests spread the gallery themselves.

## 5. What it does not do

- Not a full client-delivery platform (contracts, invoices, proofing, print ordering).
- Not photo editing or culling.
- Not long-term archival. There is a retention window and it is short by design.
- Not a face search engine, and never will be. See §3.

## 6. Pricing

Per event, scaled by gallery size, is the natural shape — it matches how photographers
already think about a shoot and how our costs actually behave. A studio subscription for
high-volume shooters is the obvious second tier.

Cost drivers: storage, image processing, face matching per scan, bandwidth on download. All
scale with guest count, which the photographer cannot predict precisely. Model this before
pricing.

## 7. Success criteria for v1

- A guest goes from QR scan to their own photos in under 30 seconds on venue wifi.
- False-positive matches: effectively zero. Each one is an incident with a post-mortem.
- Share of guests at a pilot wedding who scan. This is the number that tells us whether the
  product has a market at all.
- At least one booking enquiry traceable to a gallery at the pilot event.
