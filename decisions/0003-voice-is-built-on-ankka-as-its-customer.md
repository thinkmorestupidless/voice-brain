# 0003 — voice is built on ankka and ankka-reasoning, as a customer, and is mapped here

## Status
Accepted 2026-10-19, recording the choice made in the origin document of 2026-10-18

## Repos affected
- voice: runs on ankka (pinned 0.12.0) and calls ankka-reasoning (0.1.1) as a service caller. Owns
  the civic vocabulary and workflows. Adds nothing civic to the platform or the reasoning kernel.
  Writes what it needs from them in `notes/ankka-requests.md`.
- voice-website: unaffected in content; "built on ankka" is not a claim the site makes to residents.
- ankka-brain (the platform's brain): may list voice by name as a downstream and carry its
  requests in its roadmap; does not map voice's people, tone or website.

## Context
The origin document's section 4 draws the boundary: ankka is the runtime (entities, journals,
workflows, agents, endpoints, projections); ankka-reasoning is the epistemic model (questions,
hypotheses, sources, evidence, claims, revisions); voice is everything civic. The family's sixth
principle is to be its own customer: products built on the platform turn what they cannot do into
feature requests. voice found fourteen on its first feature, from field-level erasure to a backoff
on workflow retries, and worked around each in the open (`research.md` R1 to R19).

## Decision
voice is an ankka application and the platform's customer, not part of the platform. The dependency
runs one way: voice pins released versions of ankka and ankka-reasoning from Maven Central and
GHCR, never a branch. What voice needs and lacks is written down with what it would remove, and
the platform decides. The project is mapped in `voice-brain`, because it has a website, a
copywriter and a public of its own; the platform brain points at it by name.

## Alternatives considered
1. **Build the civic model into ankka-reasoning's process layer.** Lost: the reasoning kernel is
   general and its agent-writing and process layers are not implemented; civic concepts would
   bend it to one product.
2. **Wait for ankka spec 042 (personal data erasure) before building.** Lost: the demonstrator was
   needed now; a key per participant in the service's own secret store proves the behaviour, with
   the backup limit written in `limitations.md`, and gives way to the platform's when it ships.
3. **Map voice inside `ankka-brain` like satisfactory and ankka-reasoning.** Lost: see `0001`.

## Consequences
- Easier: ankka gets a real civic product exercising erasure, ACLs, workflows and agents; voice
  gets sharding, journals, projections and deployment for free.
- Harder: voice carries workarounds until the platform moves (sealing, the asynchronous turn,
  polling instead of streaming), each dated in `limitations.md` and the requests note.
- Each repo has to remember: a platform upgrade moves `V.ankka` and `service.json` together; the
  reasoning image is built locally until its package is public.

## Related
- `voice/ankka-voice-specification-mvp.md` section 4; `voice/notes/ankka-requests.md`
- `ankka-brain/principles.md` 6; `ankka-brain/roadmap.md`, "Things ankka's downstream has asked for"
