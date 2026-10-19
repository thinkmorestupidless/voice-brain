# VOICE workspace

`voice/` and `voice-website/` beside this file are the VOICE project's repositories, and
`voice-brain/` is the project-level context: the map of the two repos, the people, the tone of
voice, the cross-repo decisions and the shared conventions. Read it before cross-repo work; each
repo's own `CLAUDE.md` stays authoritative inside that repo.

If the task is not in a VOICE repo, ignore the rest of this file.

@voice-brain/family.md
@voice-brain/principles.md
@voice-brain/repos/README.md

Load on demand from `voice-brain/`: `people.md` before writing to or about anyone,
`tone-of-voice.md` and `audiences.md` before writing anything the public reads, `conventions.md`
before writing code, `glossary.md` for a term, `roadmap.md` before planning, `infrastructure.md`
before deploy work, `repos/<name>.md` for the repo you are in, `decisions/` for why things are
shaped as they are.

`voice` runs on ankka. When `ankka-brain/` is also beside this file, read its `repos/ankka.md` and
`repos/ankka-reasoning.md` before touching the service.
