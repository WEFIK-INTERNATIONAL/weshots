# WeShots

**Five hundred guests at a wedding. One photographer. Ten thousand photos. Every guest finds
their own, from a selfie.**

The photographer's problem is not taking the photos. It is that a drive link with ten
thousand files is a link nobody opens, and for weeks afterwards the only question anyone asks
is "when do I get my pictures?"

WeShots puts a QR code at the venue. A guest scans it, takes a selfie, consents, and gets
the photos they appear in — theirs, not all ten thousand. The gallery carries the
photographer's name and a way to book them.

WeShots is a WEFIK product.

## Two problems, one mechanism

**For the guest:** they appear in maybe forty of ten thousand photos and have no way to find
them.

**For the photographer:** every one of those five hundred guests is someone planning a
function of their own, and a shared drive link is a dead end — no branding, no attribution,
no way to get in touch. The gallery is the best lead source a wedding photographer will ever
have and almost all of them throw it away.

## Consent is the design, not a checkbox

Face matching on wedding guests means processing biometric data about people who never
signed up for anything. We have to be straight about this: it is the central design
constraint of the product, not a compliance task to bolt on at the end.

How WeShots handles it:

- **A guest opts in by taking a selfie.** No selfie, no matching, no face data. There is no
  mode that indexes every face in the album by default.
- **The selfie is used to compute a match and then deleted.** The face data derived from it
  is kept only while the guest's access lasts and is deleted with it.
- **Guests who never scan are never processed.** Their faces are not indexed, catalogued or
  stored. Attending a wedding is not consent.
- **Plain-language consent at the moment of the selfie** — what is computed, how long it is
  kept, how to delete it — not a link to terms nobody reads.
- **Delete means delete**, immediately, from the guest's own gallery page, without needing to
  contact anyone.
- **Children**: not matched. A guest can request photos of their own child through the
  photographer, as a human step.

These rules cost real functionality. That is the trade, and it is deliberate.

## What's in it

| | |
|---|---|
| **Event setup** | Photographer creates an event, uploads the gallery, gets a QR code and a link. |
| **Guest access** | Scan, selfie, consent, matched photos — in seconds, no app, no account. |
| **The gallery** | The photographer's logo and colours. Download, share, and one clear way to book them. |
| **Lead capture** | Guests who ask about booking become enquiries, with the event they came from attached. |
| **Fallback browsing** | Guests who won't take a selfie can still browse the full gallery. Nobody is locked out for declining. |
| **Photographer dashboard** | Scans, matches, downloads, enquiries, per event. |

## Who it is for

Wedding and event photographers and studios shooting 1,000+ frames per event, who currently
deliver by drive link and get no attribution or leads from it.

## Status

**Planning.** No code yet. See [`docs/ROADMAP.md`](docs/ROADMAP.md) and
[`docs/PRODUCT-SPEC.md`](docs/PRODUCT-SPEC.md).

Before building: a written review of the applicable biometric-data rules in every market this
will sell into. India's DPDP Act is the first one that matters. This is listed as the first
roadmap item and it is not optional.
