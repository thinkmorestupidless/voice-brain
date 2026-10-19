# Roadmap

What is in flight across the two repos and what waits on what. Per-repo detail is in
`voice/specs/` and each file under `repos/`. This page is only the cross-repo picture.

*As of 2026-10-19.*

## Version table

| Repo | Released | Branch in flight | Pins |
|---|---|---|---|
| voice | unreleased; spec 001 merged to `main` as PR #1 on 2026-10-19 | `docs-site`, uncommitted: the docs tool wired in | ankka 0.12.0; ankka-reasoning 0.1.1 |
| voice-website | live on Fly, no versions; last commit 2026-05-05 | none | Ghost 6 |

## Chains: what waits on what

**Finishing the demonstrator (voice spec 001, 106 of 109 tasks)**
1. T103: `scripts/deploy-local.sh` behind `just deploy-local`, and tier 5 recorded in `quickstart.md`.
2. T107: the labelled extraction evaluation set and the `Live` suite that scores it, written into
   `research.md` "Measurements". No threshold before the measurement exists.
3. T108: walk tier 4 (a person at the keyboard, three roles) and tier 5 on kind; record each
   tier's first pass; write anything the platform did otherwise into `research.md` and the traps.
4. Then the first tag, `v0.1.0`, which needs the four repository secrets and so an installation.

**Before a real resident's words**
1. Read the model provider's data terms for the account in use (`docs/privacy-and-threat-model.md`).
2. A DPIA and a documented processing basis (origin document, section 12).
3. Database backups that expire within the erasure deadline, or ankka spec 042 (personal data
   erasure) shipped so the key leaves the service's own database (`notes/ankka-requests.md` 1, 11).
4. A real cooperating representative only after privacy, accuracy and moderation readiness.

**The website catching up with the product**
1. Reconcile the copy with `voice/docs/limitations.md`: the four lines in `tone-of-voice.md`.
2. Replace Ghost's boilerplate: the "Coming soon" post, the "About this site" page, the site
   description "Thoughts, stories and ideas.", the `@ghost` Twitter handle, "© 2025 VOICE CIC"
   (no CIC is on record in either repo; confirm or remove).
3. Point "Try VOICE" at the product once it is exposed somewhere; today it opens Ghost's portal.
4. Decide whether the site stays in private mode, and what "Follow the journey" sends and from
   which address (Ghost has no mail provider configured).

**A docs site for the product**
1. Branch `docs-site` has uncommitted work (2026-10-19): `just docs`, `docs-sync` and
   `docs-serve` recipes over `tools/docs`, the family's docs tool `ankka-docs`. The pattern is
   `ankka-brain/conventions.md`, "Documentation". Where it is served, a `<name>.ankka.cloud` host
   or under `makethemlisten.uk`, is undecided.

## Things voice asks of its platform
`voice/notes/ankka-requests.md` lists fourteen, each with what it would remove from voice. None
blocks the feature. The ones that would remove the most:
- personal data erasure (ankka spec 042): removes `Sealed`, the sealing service, the key per
  participant and most of the `erasure` workflow
- a clock and the caller in `CommandContext`; a view client for workflow steps and consumers
- a gateway route timeout override, so a turn can stream instead of being polled
- a secret store a database restore cannot undo
The platform side is tracked in `ankka-brain/roadmap.md` under "Things ankka's downstream has
asked for"; voice's entries are not there yet.
