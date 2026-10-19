# voice-brain

Source of truth for everything an agent (or a new collaborator) needs to know about the VOICE
project that is not already written down inside one of its repositories: what the project is, how
the repos relate, who is involved, the decisions that cut across more than one repo, how the
project talks, and the conventions the repos share.

The family, as of 2026-10-19:

| Repo | Role |
|---|---|
| [voice](repos/voice.md) | the product: a privacy-first civic participation service on ankka, with its web interface |
| [voice-website](repos/voice-website.md) | the public site: why VOICE exists, how it works, how to get involved |

Everything about VOICE is public: both repositories, and this brain. There is no private brain
beside it. Secrets stay where they always do, out of git.

## What lives here and what does not

Each repo documents itself: `README.md`, `CLAUDE.md`, `docs/`, `specs/`, the living features and
their glossary, the theme. Those stay authoritative for anything inside one repo. This brain never
copies them; it points at them.

This brain holds only what has no single-repo home:

- the family map: what the project is, who consumes what from whom, who pins which version of whom
- who is involved and what each person owns
- the tone of voice, as it is written today on the website, and how it differs from the product's
- decisions that touch both repos, or explain why the project is shaped as it is
- conventions both repos follow, written once
- the vocabulary that crosses repo boundaries
- where things publish, as pointers
- status: what is in flight and what is waiting on what

It never holds a secret value, an installation's values, or a participant's data of any kind.

## Layout

```
voice-brain/
├── family.md            # the map: thesis, repo roles, dependency and pinning chain
├── principles.md        # the product principles and the beliefs that show up in decisions
├── people.md            # who is involved and what each owns
├── tone-of-voice.md     # how VOICE talks: the website's register and the product's
├── audiences.md         # who the project is for
├── conventions.md       # how each repo is built, tested, deployed; agent rules
├── glossary.md          # cross-repo vocabulary; the product's own glossary is in voice/
├── infrastructure.md    # where things publish and run; pointers, never secrets
├── roadmap.md           # what is in flight and what waits on what, date-stamped
├── reuse-map.md         # what is shared, what should be, what deliberately is not
├── repos/               # one file per repo, plus a status index
├── decisions/           # ADR-style log of cross-repo calls; links to in-repo logs
└── workspace/           # the CLAUDE.md to install in the directory above the checkouts
```

The file is `tone-of-voice.md`, not `voice.md` as in `ankka-brain`, because here `voice` is the
product.

## Operating principles

1. **One source, many references.** If a fact lives in a repo, link to it. If it lives here, the
   repos link here. A fact in two places is wrong in one of them by next month.
2. **Short files beat long ones.** Under about 500 words each; the per-repo files run longer
   because they carry pins, open questions and housekeeping, and are the exception.
3. **Be specific.** Exact versions, exact paths, exact names and dates.
4. **Date-stamp claims that decay.** Status, roadmap, what is in flight. Not principles, people's
   roles or vocabulary.
5. **Update the index, not just the file.** A status change goes in `repos/README.md` too. A
   cross-repo decision goes in `decisions/`.
6. **Public means public.** This brain is public. Nothing goes here that would not go on the
   website or in the repos.

## Wiring into Claude Code

Check out the repos as siblings under one directory, this repo among them, and copy or merge
`workspace/CLAUDE.md` into that directory. Claude Code loads a `CLAUDE.md` from every directory
above the one it starts in, so the brain's always-on files reach every session in both repos.
`workspace/README.md` has the steps, including what to do when the same directory also holds the
ankka family and its brain.

## Maintenance ritual

- **When a tag is pushed** in either repo: update `family.md` and the repo's row in `repos/README.md`.
- **When a feature spec is opened or closed** in `voice`: update `roadmap.md`.
- **When the website's copy changes:** re-read `tone-of-voice.md` and correct what no longer holds.
- **When a decision touches both repos:** log it in `decisions/`, then link it from the in-repo record.
- **When someone joins or changes role:** update `people.md`.
- **Monthly:** re-read `family.md` and `roadmap.md` for anything that has quietly gone stale.
