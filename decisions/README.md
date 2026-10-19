# Decisions

ADR-style log of decisions that touch **both repositories**, or that explain why the project is
shaped the way it is.

## Where decisions live

The repos keep their own records, and those stay authoritative for anything inside one repo:

| Repo | In-repo record |
|---|---|
| voice | `specs/NNN-name/research.md` (numbered R-entries, "Found during implementation"); `ankka-voice-specification-mvp.md` sections 4, 9, 13 and 14; `CLAUDE.md` rules and traps; `notes/ankka-requests.md` for what it asks of its platform |
| voice-website | commit messages only; the Railway to Fly move is in the log of 2026-05-02 |

The platform's decisions, including the ones voice leans on (the Pekko line, tag-only releases,
public images on GHCR), are in `ankka-brain/decisions/`.

This log is for the rest. When an in-repo decision turns out to constrain the other repo, add an
entry here that states the consequence and links to the in-repo entry. Do not copy the text.

## When to log here
- A choice that changes what both repos must do or must not do.
- A choice about what VOICE promises, since the website says it and the product keeps it.
- A reversal of an earlier entry (link it, mark the old one superseded).
- Anything you would want to explain in six months without re-deriving it.

## When not to log here
- Routine implementation choices.
- Anything already obvious from code, commit history or an in-repo record.
- Decisions with one repo's blast radius. Those go in that repo's record.

## File naming
`NNNN-slug.md`. Increment; never reuse a number.

## Template

```
# NNNN — Title

## Status
Accepted YYYY-MM-DD | Superseded by NNNN | Reversed YYYY-MM-DD

## Repos affected
Which repos, and what each must do or must not do as a result.

## Context
The situation and the forces at play.

## Decision
What was chosen. One paragraph.

## Alternatives considered
One to three real alternatives, with the actual reason each lost.

## Consequences
What this makes easier. What this makes harder. What each repo now has to remember.

## Related
In-repo records, specs, prior entries.
```
