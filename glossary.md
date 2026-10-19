# Glossary

Vocabulary that crosses the two repos. The product's own glossary, `voice/GLOSSARY.md`, is the
authority for every word a feature step uses, one sense each with the words to avoid; this file
holds only what an agent needs before it knows which repo it is in, and the website's terms.

## The project
- **VOICE, Voice, voice**: the project and its wordmark; the system when it acts; the repository,
  service and image. See `tone-of-voice.md` for which spelling where.
- **the product**: the `voice` repository: the service `voice`, the interface `voice-web`, the features.
- **the website, the site**: `voice-website`, the Ghost site at `makethemlisten.uk`.
- **the loop**: voice → contribution → issue → investigation → action → feedback → erasure. The
  demonstrator proves it once, end to end.
- **demonstrator, pilot**: the first release: one area, invited participants, synthetic data, a
  simulated representative. The pilot is what follows, with real people, after readiness.
- **seed pack**: `voice/seed/school-transport/`, the synthetic issue the demonstrator runs on.
- **the origin document**: `voice/ankka-voice-specification-mvp.md`, v0.1, 2026-10-18.
- **living features**: the Gherkin under `voice/features/`, run as tests and checked against the glossary.
- **the honest list**: `voice/docs/limitations.md`.

## People, as the product names them
- **participant** (a **citizen** seen from outside): pseudonymous; no name, email or identity.
- **representative**: an elected representative or the staff they authorise. The website says MP.
- **reviewer**: decides what may be published and which evidence is accepted. Not moderator.
- **operator**: runs the pilot; handles erasure; cannot read private content. Not admin.
- **reader**: anyone reading the public record, no account.
- **visitor**: someone who has opened Voice with no session yet.

## Records
- **conversation, concern**: the private talk and the structured reading of it the participant
  confirms. Nothing leaves the conversation until they share.
- **contribution, derivative, public copy**: what a participant chooses to share; the exact text
  approved; the de-identified copy that joins an issue and survives erasure.
- **four modes**: private, de-identified, for representatives only, public under a chosen name.
- **issue**: the shared public record: copies, evidence links, options, chronology.
- **evidence, claim, hypothesis, question**: reasoning's records, written and read by voice as a
  service caller; each evidence item has a state: candidate, accepted, rejected, superseded.
- **expression, option, aggregate**: an opinion on how much an issue matters and which trade-offs
  are acceptable; shown apart from evidence, as counts with a method and a caveat.
- **investigation, action, decision, outcome**: what a representative records, dated, owned, public.
- **interest, notification, development**: following an issue; one truthful update per material change.
- **sealed, `Sealed[A]`**: a personal value encrypted under a key per participant; opened only at the edge.
- **erasure, dormancy**: destroying the participant's key, on request or after 180 days without a session.
- **suppression threshold**: a count below it (5) is not shown.
- **invite code, recovery credential, session token**: the pilot's admission; the one secret that
  returns a participant to their records; what the browser holds for twelve hours.
- **refusal**: a named rule for why a request is declined, in `contracts/refusals.md`.

## The website
- **wordmark**: VOICE with the red full stop. **brand dot**: that full stop, used as a device.
- **tagline**: Politics reimagined.
- **the portal**: Ghost's members sign-up; where "Speak now" and "Stay updated" go today.
- **private mode**: Ghost's access-code gate; the site is behind it as of 2026-10-19.
- **the three calls**: Try VOICE, Follow the journey, Help make it real.
