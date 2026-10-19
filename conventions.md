# Conventions

How each repo is built, tested, deployed and worked on. `voice` follows the ankka family's
conventions, `ankka-brain/conventions.md`, and this file lists only what differs or what the
website adds.

## voice
- Spec-kit as in the family: `.specify/` with Claude integration, sequential numbering,
  `specs/NNN-name/` with `spec.md`, `plan.md`, `research.md`, `data-model.md`, `contracts/`,
  `quickstart.md`, `tasks.md`. The tick count in `tasks.md` is the status.
- **Living features.** Behaviour is Gherkin under `features/<capability>/*.feature`, run by
  `GherkinSuite`; every word a step uses is in `GLOSSARY.md` in exactly one sense, with the words to
  avoid. `just check` runs the speckit-bdd checker over features, glossary and specs; CI runs it
  too. A new term is *Proposed* until clarified or until its features pass.
- **Refusals by name.** Every refusal is in `specs/001-voice-mvp/contracts/refusals.md` and in
  `voice.domain.Refusal`; a test fails on one missing from either.
- Scala 3.9.0, JDK 21, sbt 1.12.15, munit, testcontainers; `.scalafmt.conf` identical to ankka's;
  `.githooks/pre-commit` enabled by `just hooks`; tests serialised; warning-free compile. Docker
  required. munit `--exclude-tags` wins over `--include-tags`: `Live` and `Reasoning` suites are
  lifted with `VOICE_INCLUDE_TAGS`.
- Three sbt modules: `domain` (depends on `ankka-core` only, tests in milliseconds), `service` (the
  one deployable), `seed` (a client, not in the image). The interface in `web/` is TypeScript,
  React 19, Vite, Node 24, tested with `node --test`.
- Five test tiers in `specs/001-voice-mvp/quickstart.md`, from unit suites to a kind deployment;
  each tier's first pass is recorded there with date, commit and numbers.
- `Justfile` is thin: every recipe is one command. Logic lives in `scripts/`.
- Rules that hold in every change: handlers return effects; the model is called only from workflow
  steps; time and the caller arrive in the command; no personal value leaves a `Sealed` except at
  the edge; every endpoint declares an ACL; no model call on a request path.
- Deploy: only a `v*` tag, or a by-hand run, deploys; the workflow declines until the repository
  secrets exist. Versions from sbt-dynver; no `ThisBuild / version`. No installation value, secret
  or hostname in the repository; names only.
- Traps go in `CLAUDE.md`, dated, newest first, the day they cost time.

## voice-website
- A Ghost theme, `content/themes/voice/`, Handlebars. The home page is `home.hbs`, with the copy in
  the template; `default.hbs`, `partials/` and `screen.css` carry the frame and the palette.
- Posts and pages are content, edited in Ghost, stored in the database on the Fly volume, not in
  git. A change to a post is not a commit; a change to the theme is.
- Every push to `main` deploys to Fly.io through `.github/workflows/deploy.yml`. No tags, no
  versions: the theme's `package.json` says 1.0.0 and does not move.
- Local: Ghost CLI, Node per `.nvmrc`, `config.development.json`, SQLite in `content/data/`
  (gitignored). The `ghost:ghost-local` and `ghost:ghost-themes-templates` skills apply.
- Copy changes are Lee's; check them against `voice/docs/limitations.md` (`principles.md` 14).

## Git, both repos
- `main` is the deployable branch. Commit messages are sentence-case statements of the resulting
  fact. Trailer `Co-Authored-By: Claude Fable 5.1 <noreply@anthropic.com>` on commits made with Claude.

## Agents working in the family
- Read the repo's `CLAUDE.md` first, then `family.md` here. In `voice`, read `GLOSSARY.md` before
  writing a feature step, interface text or a notification.
- Read `tone-of-voice.md` and `audiences.md` before writing anything a person outside the project reads.
- Never put a real person's words, synthetic or not, in this brain. Never publish by hand.
