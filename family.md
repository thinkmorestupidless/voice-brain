# The VOICE family

*As of 2026-10-19.*

## Thesis
VOICE is a civic participation project. A person talks to it, in private, about what matters to
them; it understands what they said and checks that understanding with them; what they choose to
share joins what everyone else is saying; the people elected to act on it see it, record what they
do, and the person hears back truthfully. Their personal data can be erased while the public
record stands. The website's line for it is "a political system that can finally listen".

Two repositories carry it: the product, built on ankka, and the public site that says why it exists
and invites people in. Both are public, and so is this brain.

## Roles

| Repo | Is | Relationship to the other |
|---|---|---|
| voice | the product: one ankka service `voice`, one web-hosted interface `voice-web`, the living features that define its behaviour | does what the website says; its `docs/limitations.md` is the limit of what the website may claim |
| voice-website | the public site: a Ghost theme and its deployment on Fly.io | says why and how, collects interest, owns the wordmark and the public copy; links to nothing in the product yet |

Related and mapped elsewhere: `ankka`, the platform voice runs on, and `ankka-reasoning`, the
evidence service it calls, are in `ankka-brain`. voice is an ankka application but is mapped here,
not there (`decisions/0003`).

## Dependency and pinning chain

| Consumer | Consumes from | What | Pinned at | Mechanism |
|---|---|---|---|---|
| voice | ankka | `ankka-{core,sdk,runtime,http,agent,auth-oidc,telemetry-otlp,testkit}` | 0.12.0 | `V.ankka` in `project/Dependencies.scala` and `runtime` in `service.json`, moved together; Maven Central |
| voice | ankka | the `ankka` CLI, `ankka local web`, `ankka mcp`, the Claude Code skills under `.claude/skills/` | 0.12.0 | installed by hand; skills copied in by `ankka init` |
| voice | ankka-reasoning | the `reasoning` service, run beside voice and called as `service:voice/voice` | image `ghcr.io/thinkmorestupidless/ankka-reasoning:0.1.1` | compose profile `reasoning`, `scripts/deploy-local.sh`; built from the sibling checkout's tag by `scripts/reasoning-image.sh` because the package cannot be pulled anonymously |
| voice | speckit-bdd | the checker that holds features, glossary and specs together | `v0.2.0` | `uvx --from git+...` in `Justfile` and `ci.yml` |
| voice-website | Ghost | the CMS | image `ghost:6-alpine`; local install 6.36.0 | `Dockerfile`; `.nvmrc` 24 |
| voice-website | voice | nothing yet | n/a | the site's calls to action go to Ghost's own portal and to email |

Nothing consumes voice-website. Nothing pins voice: it has no release.

## Where each kind of thing lives
- The product's own documentation: `voice/docs/` (`product.md`, `architecture.md`,
  `privacy-and-threat-model.md`, `limitations.md`). No docs site yet.
- The origin document: `voice/ankka-voice-specification-mvp.md`, v0.1 of 2026-10-18. The feature
  spec restates it; where they disagree the feature spec wins.
- Feature specs: `voice/specs/NNN-name/` (spec-kit). The living features: `voice/features/`, one
  directory per capability; their words: `voice/GLOSSARY.md`.
- The public copy: `voice-website/content/themes/voice/home.hbs`. Posts and pages live in Ghost's
  database on the Fly volume, not in git.
- The wordmark, logos and photos: `voice-website/content/themes/voice/assets/images/`.
- What voice asks of its platform: `voice/notes/ankka-requests.md`.
- The family map, people, tone of voice, cross-repo decisions: here.

## Release channels
- voice: a `v*` tag runs `.github/workflows/deploy.yml`: image to the repository's GHCR, deploy to
  the ankka installation the repository secrets name. Until those secrets exist the job declines.
  No tag yet.
- voice-website: every push to `main` deploys to Fly.io. No tags. See `decisions/0002` and
  `infrastructure.md`.
