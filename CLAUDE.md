# voice-brain: agent context

This repository is the project-level context for VOICE: the product repository `voice` and the
public site `voice-website`. Read the always-on files below before cross-repo work; load the rest
on demand. Everything here is public.

## Always on

@family.md
@principles.md
@repos/README.md

## Load on demand

- `people.md`: who is involved and what each owns. Load before writing to or about either person.
- `tone-of-voice.md` and `audiences.md`: load before writing anything a resident, a representative or the public will read, including website copy, interface text and notifications.
- `conventions.md`: how each repo is built, tested, deployed; agent rules. Load before writing code.
- `glossary.md`: cross-repo vocabulary. The product's own glossary, `voice/GLOSSARY.md`, is the authority for every word a feature step uses.
- `infrastructure.md`: where things publish and run. Load before deploy or release work.
- `roadmap.md`: what is in flight and what waits on what. Load before planning.
- `reuse-map.md`: what is shared and what deliberately is not.
- `repos/<name>.md`: one per repo; load the one you are working in.
- `decisions/`: cross-repo decisions; the README lists where each repo's own log is.
- `workspace/`: the parent-directory `CLAUDE.md` and how to install it.

## Operating notes

- Each repo's own `CLAUDE.md`, `docs/`, `specs/`, features and glossary stay authoritative for
  anything inside that repo. This brain points at them and never restates them.
- `voice` is an ankka application. Its platform is mapped in the sibling `ankka-brain`, when
  present; read `ankka-brain/repos/ankka.md` and `ankka-reasoning.md` before touching the service.
- Status claims here decay. Check the date line before trusting one; update it when you touch it.
- A decision that changes what both repos must do goes in `decisions/`, then gets linked from each
  repo's in-repo record.
- No secret value, no installation value, no participant data, synthetic or not, goes here.
- Checkouts are siblings under one directory. Relative paths in this brain assume that.
