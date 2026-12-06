# Repos

One file per repository. This table is the at-a-glance board; each file has the detail.

| Repo | Role | Stage | Release | Pins | Last touched | Visibility |
|---|---|---|---|---|---|---|
| [voice](voice.md) | the product on ankka | building; spec 001 at 106 of 109 tasks, merged to `main` | unreleased | ankka 0.12.0; ankka-reasoning 0.1.1 | 2026-10-19 | public |
| [voice-website](voice-website.md) | the public site | released, live on Fly behind private mode | continuous, no versions | Ghost 6 | 2026-05-05 | public |

Status as of 2026-10-19.

## Related repositories without a file here
Mapped in `ankka-brain`: `ankka` (the platform voice runs on) and `ankka-reasoning` (the evidence
service it calls). Their pins are in `../family.md`.

`thinkmorestupidless/.github` holds the security policy, the contributing page (contributions under
the Developer Certificate of Origin 1.1) and the issue forms that GitHub shows on `voice` and
`voice-website`, shared with the ankka family (2026-12-06). Neither repository carries its own.

`main` is protected on both since 2026-12-06: changes by pull request only, administrators
included, signed commits required (a merge made by GitHub is signed), no force push. voice requires
`service`, `web` and `features` on a head up to date with `main`; voice-website has no check on a
pull request, so none is required, and a merge to `main` is still what deploys it.

## Stage legend
- **designing**: docs and specs only, nothing runs
- **building**: code exists, no release
- **released**: at least one tag, or a site that is live
- **maintenance**: frozen, patches only
- **archived**: no further work

## How to add a repo
1. Copy `_template.md` to `repos/<name>.md` and fill it from the repo's own docs.
2. Add a row above and to the map in `../family.md`.
3. If it consumes or is consumed by a sibling, add the pin to the chain table in `../family.md`.
4. Add the repo's in-repo decision log to the table in `../decisions/README.md`.
5. If someone new owns it, add them to `../people.md`.
