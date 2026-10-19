# 0001 — A brain repository for VOICE

## Status
Accepted 2026-10-19

## Repos affected
voice and voice-website. Each gains a line in its `CLAUDE.md` pointing at `../voice-brain`.
Neither moves any content here.

## Context
Two repositories carry one project, made by two people with different tools: a Scala service with
living features and a spec-kit record, and a Ghost theme with copy. The picture across them (what
the website claims and what the product can do, who owns which words, what pins what, what waits
on what) lived in two heads and in a project summary PDF. The ankka family had solved the same
problem on 2026-09-30 with `ankka-brain`, and voice already follows that family's conventions. A
company-wide brain tried on 2026-05-06 holds empty templates for both repos.

## Decision
A separate public repository `voice-brain`, sibling checkout to the two repos, on the `ankka-brain`
pattern: the family map, people, tone of voice, audiences, conventions, glossary pointers,
infrastructure pointers, roadmap, reuse map, cross-repo decisions, and one short file per repo
that points into that repo's own documents. Plain Markdown in git, wired into Claude Code by a
`CLAUDE.md` with `@imports` and a pointer line in each repo. The tone-of-voice file is named
`tone-of-voice.md`, because here `voice` is the product.

## Alternatives considered
1. **Fill the company brain's `projects/voice.md` instead.** Lost: that brain is private to the
   company, skeletal, and the wrong shape for a project with its own people and tone.
2. **Add voice to `ankka-brain` as another ankka application.** Lost: voice is a product with a
   website, a copywriter and a public of its own; the platform brain would carry copy and people
   it has no use for, and the website is not an ankka repo at all. The platform brain lists voice
   by name as a downstream (`0003`).
3. **A `docs/family.md` inside `voice`.** Lost: the website's people would be editing the product
   repository to change a sentence about tone.

## Consequences
- Easier: one place to answer "what does the site promise and can the product keep it", "who
  owns this word", "what waits on what".
- Harder: another thing to keep current. The maintenance ritual in `README.md` names the triggers.
- Rule: public means public. Nothing goes here that would not go on the website.

## Related
- `../README.md`, `../family.md`
- `ankka-brain/decisions/0001-adopt-ankka-brain.md`
