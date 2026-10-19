# 0002 — The product and the website are separate repositories with one promise between them

## Status
Accepted 2026-10-19, recording a split made on 2026-05-02 and 2026-10-18

## Repos affected
- voice-website: owns the public copy, the wordmark and the invitation. Deploys on every push to
  `main`. Must not claim what `voice/docs/limitations.md` rules out.
- voice: owns what the system does and the words it uses for it (`GLOSSARY.md`). Deploys only on
  a tag. Must keep `docs/product.md` and `docs/limitations.md` current, because the website is
  checked against them.

## Context
The website came first, in May 2026, as a Ghost theme by the copywriter, to put the idea in front
of people. The product came in October 2026 as an ankka application with a feature spec, living
features and twelve product principles. They have different authors, tools, speeds and release
models: content versus code, push versus tag, Fly versus an ankka installation. Some of the
website's lines now go past what the product's principles allow.

## Decision
Keep two repositories. The website says why and invites; the product does. The boundary is the
honest list: the website may say anything the product's `limitations.md` does not rule out, in its
own register, and nothing it does. The product's glossary is the authority for what things are
called; the website may use a reader's word (MP) where the product uses the precise one
(representative), and the tone-of-voice file says so. The website links into the product once the
product is exposed somewhere; until then its calls to action go to Ghost's portal and to email.

## Alternatives considered
1. **One repository, the site under `web/` or `site/`.** Lost: the copywriter would commit into a
   Scala build; the site would wait for a tag to change a sentence; CI would run sbt for a copy change.
2. **Replace the Ghost site with pages served by the product's interface.** Lost: the product is
   not deployed anywhere public and has no release; the site is live today. Open for later, once
   the product is exposed and a docs site exists.
3. **Let the copy stand as aspiration, unchecked.** Lost: principle 1, heard not merely reassured,
   and principle 10, honest signal quality, apply to the first thing a person reads, not only to
   notifications.

## Consequences
- Easier: each repo keeps its own speed and tooling; the copywriter needs nothing but Ghost and git.
- Harder: two places to keep in step by hand. The check is a process (`conventions.md`,
  "voice-website"), not a test.
- Each repo has to remember: the website's departure from "only a tag publishes" is deliberate and
  bounded to content; the product's `limitations.md` is read by someone writing copy, so it stays
  in plain words.

## Related
- `../tone-of-voice.md`, last section; `../roadmap.md`, "The website catching up with the product"
- `voice/docs/limitations.md`, `voice/docs/product.md`
