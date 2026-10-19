# voice

## One-liner
A privacy-first civic participation service on ankka. A resident talks privately about a local
problem, confirms what voice understood, shares exactly what they choose, and hears what
representatives recorded about it; anyone can read and search the public issues; a participant can
have their personal data erased. A demonstrator for a pilot, on synthetic data.

## Why it exists
To prove one complete loop, voice → contribution → issue → investigation → action → feedback →
erasure, with transparent states, source-backed explanations and real privacy controls, before any
real resident is asked to take part. It is its own repository because it is a product with its
own principles, features and release, not a sample in the platform; and because the website moves
at a different speed with different people (`../decisions/0002`).

## Status
- Stage: building; feature 001 (the MVP demonstrator) at 106 of 109 tasks, merged to `main`
- As of: 2026-10-19
- Current release: unreleased; no tag
- Visibility: public

## Where it lives
- Repo: github.com/thinkmorestupidless/voice (created 2026-10-18)
- Local: ~/Documents/projects/thinkmorestupidless/voice; branch `docs-site` checked out, `main` plus uncommitted docs-tool recipes
- Publishes, on a `v*` tag: images `voice` and `voice-web` to the repository's GHCR; a deploy to
  the installation the repository secrets name. Nothing to Maven Central (`publish / skip`).
- Runs: laptops and kind only, as of this date

## Depends on / depended on by
- **ankka 0.12.0**: `ankka-{core,sdk,runtime,http,agent,auth-oidc,telemetry-otlp,testkit}`;
  `V.ankka` and `service.json`'s `runtime` move together; then `sbt schema` and a fresh local
  database (README, "Upgrading ankka"). The CLI, `ankka local web` and the skills at the same version.
- **ankka-reasoning 0.1.1**: the `reasoning` service beside it, called as a service caller for
  questions, hypotheses, claims, evidence and answers; its graph tier is optional. The image is
  built locally from the sibling checkout's tag.
- **speckit-bdd v0.2.0**: the features checker.
- Nothing depends on voice. The website links to nothing in it yet.

## Read first
1. `CLAUDE.md`: the layout, the four rules of the repository, and the dated traps. Read before any change.
2. `docs/product.md`, `docs/architecture.md`, `docs/privacy-and-threat-model.md`, `docs/limitations.md`: what it does, how, what each audience can read, what it does not do.
3. `GLOSSARY.md` and `features/`: every word in one sense, and the behaviour as Gherkin. Before writing a step, interface text or a notification.
4. `specs/001-voice-mvp/`: `spec.md` (seven user stories), `research.md` (R1 to R19, "Found during implementation", measurements), `contracts/` (`http-api.md`, `refusals.md`, `reasoning-integration.md`, `deployment.md`), `quickstart.md` (the five tiers), `tasks.md` (the status).
5. `ankka-voice-specification-mvp.md`: the origin document, v0.1 of 2026-10-18; the feature spec wins where they disagree.
6. `notes/ankka-requests.md`: what it asks of ankka and ankka-reasoning.
7. `seed/school-transport/README.md`: the synthetic issue and its licences.

## Conventions specific to this repo
See `../conventions.md`, "voice". Beyond the family's: living features with a checked glossary;
refusals by name; three modules with `domain` on `ankka-core` only; the five tiers; `Live` and
`Reasoning` suites excluded by default.

## Open questions
- 2026-10-19: T103, T107, T108 open: the kind deploy script, the extraction evaluation set, and
  the recorded walks of tiers 4 and 5. No tag until then.
- 2026-10-19: which installation it deploys to, and so when the four repository secrets exist.
- 2026-10-19: a docs site: branch `docs-site` has uncommitted Justfile recipes for the family's docs tool (`tools/docs`); no pages committed yet, and no host chosen.
- 2026-10-19: the name in prose, `Voice` or `voice`; the repo uses both (`../tone-of-voice.md`).
- 2026-10-19: erasure rests on a key in the service's own database until ankka spec 042 ships;
  backups must expire within the erasure deadline. Carried in `docs/limitations.md`.
- 2026-10-19: the reasoning image cannot be pulled anonymously; `scripts/reasoning-image.sh` builds it.

## Recent moves
- 2026-10-19: PR #1 merged: the whole MVP demonstrator (spec 001), seven feature directories,
  three endpoints, the sealing layer, the asynchronous turn, erasure by key destruction, the seed
  pack, the web interface, CI and the deploy workflow.
- 2026-10-18: repository created from `ankka init`; origin document and feature spec written the same day.
