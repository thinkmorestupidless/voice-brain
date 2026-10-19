# voice-website

## One-liner
The public site for VOICE: a Ghost theme that says why the project exists, how it works and how to
get involved, deployed on Fly.io at `makethemlisten.uk`.

## Why it exists
To put the idea in front of people before the product can: residents who might take part,
representatives who might cooperate, and the developers, designers, donors and believers the
third call to action asks for. It is its own repository because it is content and a theme, edited
by the copywriter and deployed on every push, with none of the product's build or tests
(`../decisions/0002`).

## Status
- Stage: released; live, behind Ghost's private mode
- As of: 2026-10-19 (last commit 2026-05-05)
- Current release: continuous; the theme says 1.0.0 and does not move
- Visibility: public

## Where it lives
- Repo: github.com/thinkmorestupidless/voice-website (created 2026-05-02)
- Local: ~/Documents/projects/thinkmorestupidless/voice-website; a local Ghost 6.36.0 install,
  `versions/` and `current` gitignored
- Publishes: nothing; deploys itself
- Runs: Fly.io app `voice-website`, region `lhr`; `https://makethemlisten.uk` answers `302` to
  `/private/` as of 2026-10-19

## Depends on / depended on by
- **Ghost 6** (`ghost:6-alpine`); Google Fonts for Hanken Grotesk, Cormorant and Alex Brush.
- Nothing from `voice`, and nothing depends on it. Its three calls to action go to Ghost's portal
  (`#/portal/signup`) twice and to email once.

## Read first
1. `content/themes/voice/home.hbs`: the copy, in six sections: hero, the problem, welcome, how it works, photos, the calls to action.
2. `content/themes/voice/partials/footer.hbs` and `navigation.hbs`: the frame, the sign-up form, the copyright line.
3. `content/themes/voice/assets/css/screen.css`: the palette and type, first 70 lines.
4. `Dockerfile`, `fly.toml`, `.github/workflows/deploy.yml`: how it ships. The theme is staged outside the volume and copied in on every start, because files copied into a volume path are dropped.
5. `content/settings/routes.yaml`: the collection and taxonomies.
6. The Ghost database is not in git; what the site shows for posts, pages, title and description is whatever is on the Fly volume.

## Conventions specific to this repo
See `../conventions.md`, "voice-website". Deploys on push to `main`, not on a tag: the one
departure from the family's "only a tag publishes", chosen because the site is content.

## Open questions
- 2026-10-19: the copy's claims against the product's limitations (`../tone-of-voice.md`, last section).
- 2026-10-19: Ghost boilerplate still in place in the local database and presumably production: the "Coming soon" post, the "About this site" page, the description "Thoughts, stories and ideas.", `@ghost` for Twitter, Facebook `ghost`.
- 2026-10-19: "© 2025 VOICE CIC" in the footer. No community interest company is on record in either repo; confirm or remove.
- 2026-10-19: private mode: keep it until the copy is reconciled, or open the site.
- 2026-10-19: no mail provider; the footer's "Stay in the loop" form collects members Ghost cannot email.
- 2026-10-19: four screenshots, a `.pages` file and the project summary PDF sit at the repository root; the PDF is the only one the brain draws on. Move or remove.
- 2026-05-05: three `railway/code-change-*` branches remain on the remote from the Railway attempt.

## Recent moves
- 2026-05-05: Fly.io deploy on push to `main`; theme re-copied on redeploy.
- 2026-05-02: redesigned welcome, how-it-works and photo sections; SVG logos and generated images; moved from Railway to Fly.io with SQLite.
- 2026-05-01: theme and project created.
