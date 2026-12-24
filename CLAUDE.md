# WeShots — working notes for Claude

**Read this first.** Then `docs/PRD.md`, `docs/DECISIONS.md`, `docs/TASKS.md`.

## What this is

Event photo delivery. A guest at a wedding scans a QR, takes a selfie, consents, and gets the
photos they appear in — not all ten thousand. The gallery carries the photographer's branding
and a way to book them, which turns five hundred guests into five hundred leads.

## State

**No code.** **T0 is a legal review and it is not optional, not parallelisable with building
the matcher, and not something to work around.** Read ADR-0001 before anything else.

## Before you write a line

This product processes **biometric data about people who never signed up for anything.** A
wedding guest did not ask to be in a face-matching system; they went to a wedding.

That is the central design constraint, not a compliance task to bolt on at the end. If T0's
legal review concludes the product is unworkable as specified, **that is a useful outcome** and
far cheaper now than after the matcher is built.

## The consent rules are normative

These are requirements. They are not tunable for a better demo.

1. **No face in the gallery is processed until a guest opts in with a selfie.** The gallery is
   stored as images. It is **never pre-indexed into face data.**
2. **The selfie is deleted once matching is complete.** It is never stored as a photo.
3. The derived face representation lives only as long as the guest's access (default 30 days
   after the event) and is deleted when access ends or when the guest asks, whichever is first.
4. Consent text appears **before the camera opens**, in plain language, in the guest's
   language, naming what is computed, where it is stored, for how long, and how to delete it.
5. A guest deletes their face data and access themselves, from the gallery, **with no human in
   the loop and no account**.
6. **Declining does not lock a guest out.** The full gallery stays browsable.
7. **Children are not matched.** No exception path in the product.
8. Event deletion and retention expiry delete everything derived. Deletion is real deletion.

### What these rules rule out
A "we indexed everyone, search by name" experience. It would be a far better demo. It also
means processing biometrics for hundreds of people who were never asked. We are not doing it.

## Design facts

- **Matching is precision-first.** Showing a guest someone else's photos is a privacy
  incident. Missing a few of their own is a minor disappointment. The confidence floor is a
  server-side constant with a documented rationale — **not a tunable a support conversation
  can lower for an impatient customer.**
- **No cross-event linking.** Matching is scoped to one event. Nothing is carried between
  events. This is the line between a photo delivery tool and a face database, and it is not
  crossed.
- **Face matching runs in our own infrastructure.** Sending guests' faces to a third-party
  vision API makes the consent promise depend on another company's retention policy, and we
  could not honestly make it. See ADR-0003.
- **Face data is stored separately from photos**, with a shorter lifecycle. A photo may outlive
  the event; a face representation must not.
- **Retention is enforced in three places**: storage lifecycle rules, a scheduled expiry sweep,
  and access grants with a hard expiry checked on every read. Application logic will eventually
  have a bug.

## Things to refuse

- Pre-indexing a gallery's faces before any guest opts in.
- Matching children.
- Linking a face across events, or naming faces.
- Lowering the confidence floor for a customer who wants more matches.
- Any feature that would make the product a searchable face database.

## How WEFIK builds

This section is the same in every WEFIK product repository. It is the house standard, set by
`wekids`, which is the most mature product in the organisation.

### Stack
- **Front end**: Vite + TypeScript, shipped as an installable PWA.
- **Services**: Node 20+, TypeScript, ES modules.
- **Database**: Postgres (Supabase) where one is needed; row-level security for tenancy.
- **Hosting**: Cloudflare Workers, Pages and R2.
- **Tests**: Vitest for units, Playwright for end-to-end.
- **TypeScript**: `strict`, plus `noUncheckedIndexedAccess` and `exactOptionalPropertyTypes`.
  Do not weaken these to make code compile. Fix the code.

### Conventions
- Named exports. No default exports.
- `type` over `interface` for unions and aliases; `interface` for object shapes that get
  implemented.
- No `any`, and no `as` cast that discards a real type error. If a cast is unavoidable,
  comment why on the line above.
- Comments explain *why*, never *what*. Code that needs a comment to say what it does should
  be renamed instead.
- A function that cannot do its job returns a typed failure or throws. It does not return a
  plausible-looking default. **Silent fallbacks are the house's least favourite bug.**

### Definition of done
A task is done when all of these hold. Not before.
1. `npm run typecheck` passes with no errors.
2. `npm test` passes, and the new behaviour has tests that would fail without the change.
3. Edge cases and failure paths are tested, not just the happy path.
4. No `TODO` left in code you wrote. Either do it or put it in `docs/TASKS.md`.
5. The README or docs are updated where the change makes them wrong.
6. You have actually run it, not only tested it.

### Honesty rules — these are not negotiable
- **Never report work as complete when it is not.** If tests fail, say so and show the output.
- **Never fabricate a result.** If something could not be verified, say it was not verified.
- **Never mock a result to make a test pass.** A test that asserts a stub is a test that
  asserts nothing.
- If a check cannot run, report it as inconclusive. "Could not tell" and "it is fine" are
  different answers and conflating them makes the product lie.
- If you disagree with a decision in `docs/DECISIONS.md`, say so and argue it. Do not
  silently build it the other way.

### Which skills to use
Invoke these rather than improvising. If one applies, it is not optional.

| When | Skill |
|---|---|
| Before planning any feature | `superpowers:brainstorming`, then `superpowers:writing-plans` |
| Working through an approved plan | `superpowers:executing-plans` |
| Writing any new logic | `superpowers:test-driven-development` |
| A bug whose cause is not obvious | `superpowers:systematic-debugging` |
| Before claiming anything is finished | `superpowers:verification-before-completion` |
| Anything a user will see | `ui-consistency:finding-patterns` → `planning` → `implementing` → `verifying` |
| Reviewing your own diff | `code-review` |
| Touching auth, payments or personal data | `security-review` |

Do not spawn subagents unless a task below says to. Work inline.

### Git
- Branch per task: `claude/<short-topic>`.
- Commit messages say what changed and why, in prose. No bullet-point dumps of file names.
- Do not push to `main` directly once the repository has real code.
- Do not commit `.env`, keys, certificates or credentials. Check before every commit.
