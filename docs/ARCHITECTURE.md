# WeShots — Architecture

Draft.

## Shape

```
 Photographer (upload, dashboard)        Guest (QR → selfie → gallery)
          │                                         │
          ▼                                         ▼
  ┌───────────────┐                       ┌──────────────────┐
  │  upload +     │                       │   guest gallery   │
  │  processing   │                       │   (web, no app)   │
  └───────┬───────┘                       └─────────┬────────┘
          │                                         │
          └──────────────────┬──────────────────────┘
                             ▼
                  ┌─────────────────────┐
                  │     WeShots API     │
                  └──────────┬──────────┘
         ┌──────────────┬────┴─────┬──────────────┐
         ▼              ▼          ▼              ▼
  ┌────────────┐ ┌───────────┐ ┌────────┐ ┌──────────────┐
  │   object   │ │ Postgres  │ │ face   │ │   job queue  │
  │   store    │ │ (events,  │ │ match  │ │ (ingest,     │
  │  (photos)  │ │  grants)  │ │ engine │ │  expiry)     │
  └────────────┘ └───────────┘ └────────┘ └──────────────┘
```

## Stack

| Layer | Choice | Why |
|---|---|---|
| Guest gallery | Web, no app, aggressive image optimisation | Hundreds of guests on one venue's wifi. |
| Photographer app | Installable web app | Uploads of thousands of files need resumability. |
| Storage | Object store (R2) with lifecycle rules | Retention expiry enforced by the storage layer, not only by application code. |
| Database | Postgres | Events, guests, access grants, enquiries. |
| Face matching | Detection and embedding, running in our own infrastructure | See below — this choice is consequential. |
| Jobs | Durable queue | Ingest, thumbnailing, expiry sweeps. |
| Hosting | Cloudflare Workers + Pages + R2 | Matches `wekids`. |

## The parts that need care

### 1. Face matching should not be a third-party API
Sending wedding guests' faces to an external vision API means the consent promise in the spec
now depends on another company's retention policy and we cannot honestly make it. Running
detection and embedding ourselves costs more engineering and is the only way the promise is
real. **If this is revisited for cost reasons, the consent section of the spec has to be
rewritten first, in public.**

### 2. Retention is enforced in three places
Application logic will eventually have a bug. Retention is belt and braces:
- Storage lifecycle rules on the bucket.
- A scheduled expiry sweep.
- Access grants that carry a hard expiry and are checked on every read.

### 3. Face data is stored separately from photos
Embeddings live in their own store with their own lifecycle, shorter than the photos'. A
photo may outlive the event; a face representation must not.

### 4. Ingest at scale
Ten thousand full-resolution files per event. Resumable uploads, parallel thumbnailing,
progress the photographer can watch, and the ability to resume after a dropped connection
without re-uploading what landed.

### 5. Venue wifi is terrible
Guest gallery pages are small, images are served at device-appropriate sizes, and the selfie
is captured and compressed client-side before upload. The 30-second target is measured on a
congested network, not on an office connection.

### 6. Precision over recall, enforced in code
The confidence floor is a server-side constant with a documented rationale, not a tunable a
support conversation can lower for an impatient customer.

## Repository layout (planned)

```
app/            Photographer app and guest gallery
api/            API, upload handling, access grants
packages/
  faces/        Detection, embedding, matching, confidence policy
  ingest/       Resumable upload, thumbnailing, pipeline
  retention/    Expiry sweeps, deletion, grant lifecycle
  db/
tests/
docs/
brand/
```

## Open questions

1. **Legal review of biometric handling under India's DPDP Act and any other target market.
   Blocking — before a line of matching code.**
2. Which detection and embedding models, self-hosted, at what cost per scan?
3. Where does matching run — on upload (pre-index, rejected by the spec) or on demand per
   guest (slower, consent-compatible)? The spec forces on-demand; confirm it is fast enough
   to hit 30 seconds, and if not, the answer is better engineering, not pre-indexing.
4. Default retention window: 30 days proposed. What do photographers actually need?
