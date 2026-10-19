# Infrastructure

Where the two repos publish and run. Pointers and names only; no values. An ankka installation's
values are never in this brain; the installation voice deploys to is named in the repository
secrets and nowhere else.

*As of 2026-10-19.*

## Accounts
- GitHub org `thinkmorestupidless`; repos `voice` and `voice-website`, both public.
- Fly.io app `voice-website`, region `lhr`.
- The domain `makethemlisten.uk` points at the Fly app; the specification names it as the public site.

## The website
| What | Where |
|---|---|
| Runs | Fly.io app `voice-website`, one shared-cpu machine, 512 MB, `auto_stop_machines`, `min_machines_running = 1` |
| Image | `ghost:6-alpine` plus the theme, from `Dockerfile`; the theme is copied into the volume on every start |
| Database | SQLite at `content/data/ghost.db` on the volume `ghost_content` |
| Deploys | `.github/workflows/deploy.yml` on every push to `main`, `flyctl deploy --remote-only` |
| Public state | behind Ghost's private mode (an access code) as of 2026-10-19; `https://makethemlisten.uk` answers `302` to `/private/` |
| Content | posts, pages, navigation, site title and description are in the database, not in git; the local `content/data/ghost-local.db` is gitignored and may differ from production |
| Email | Ghost `mail.transport: Direct`; no provider configured |

## The product
| What | Where |
|---|---|
| Images | `voice` and `voice-web`, pushed to the repository's GHCR by the deploy workflow on a `v*` tag; a GHCR package is private until made public once |
| Deploys | the ankka installation named by the repository secrets; `ankka services apply` from the workflow; exposure is a by-hand decision taken once, `ankka services expose voice-web` |
| Descriptors | `service.json` (service `voice`, runtime `0.12.0`, instance type `small`) and `web/service.json` (`voice-web`, web hosting on port 3000, mounts `/api` to `voice`) |
| Beside it | `reasoning` from `ankka-reasoning`, image `ghcr.io/thinkmorestupidless/ankka-reasoning:0.1.1`, applied by the same scripts |
| Staff identity | an OIDC issuer named `staff`, audience `voice-staff`; locally Keycloak from `compose/keycloak/voice-staff.json` on host port 8180 |
| Locally | `just up` (Postgres, reasoning and its Postgres, Keycloak), `just run` on `:9000`, `just web` on `:3000`, `just seed`; `just up-graph` adds Kafka, Neo4j and the merge sink; `just deploy-local` onto a kind installation |
| Console | `ankka local console` on `:9889` |

## Secret names, never values
- GitHub Actions, `voice`: `ANKKA_URL`, `ANKKA_TOKEN`, `ANKKA_PROJECT`, `ANKKA_CA` (optional).
- GitHub Actions, `voice-website`: `FLY_API_TOKEN`.
- The project secret on the installation: `voice-secrets`, keys `VOICE_INVITE_CODES`,
  `VOICE_SESSION_KEY`, `ANTHROPIC_API_KEY`, set with `ankka projects secrets set`.
- Laptop: `voice/.env.local` (gitignored; `.env.local.example` lists the names), `~/.ankka/`.
- Ghost's own: the admin account and the private-mode password, in the database and on Fly.

## What runs where, in one line
The website is live on Fly behind a password. The product runs on laptops and kind only; no tag,
no installation yet.
