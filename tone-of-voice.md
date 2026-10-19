# Tone of voice

How VOICE talks. Inferred from what is written today: the website's copy by Lee Maddox and the
product's documents by Trevor Burton-McCreadie. Two registers exist and they do not yet agree;
the last section says where. Correct this file where it is wrong.

*As of 2026-10-19.*

## The website's register
Short lines that land. A claim, then the next. "A political system that can finally listen."

- **Second person and we.** "You speak. It understands. Together, it decides." "The system wasn't
  built to listen. We're building one that is."
- **Triads and refusals.** "Not a survey. Not an agenda. Not ignored. Acted on." "Real people. Real
  conversations. Real change."
- **One emotional beat per headline**, set in italic script: *listen*, *one that is*, *it decides*,
  *Real change*, *Help make this real*.
- **The everyday example**, named and placed: a GP appointment for my dad, shift work, the 36 bus,
  North Durham. Never an abstraction where a person would do.
- **Direct invitations** with an arrow: "See how it works →", "Speak now →", "Let's talk →".
- **Warmth over caution.** Contractions, em dashes in body copy, "Let's make it happen."

## The product's register
Plain, declarative, specific; the ankka family's. "It is not a poll, a petition or a vote." A
limitations page. Sentence case, backticks for identifiers, no exclamation marks, exact numbers
and dates. Interface text, notifications and refusals are written in this register and in the
glossary's words: a notification "never says a problem is solved unless the record does".

## Shared mechanics
- British spelling: licence, recognise, behaviour. American only where an API or upstream name uses it.
- One sense per word, from `voice/GLOSSARY.md`: participant not user, representative not MP in the
  product, reviewer not moderator, operator not admin. The website may say MP to a reader; the
  product never does.
- No emoji. No "simply", "just", "easily", "leverage", "seamless", "journey" in the product; the
  website uses "journey" today ("Follow the journey") and that is Lee's call.

## The wordmark
`VOICE` in capitals with a red full stop: **VOICE.** Tagline: *Politics reimagined.* The dot
carries through the site (`brand-dot`). Assets: `voice-website/content/themes/voice/assets/images/`
(`logo.svg`, `logo-negative.svg`, `logo-tagline.svg`, `logo-tagline-negative.svg`). Palette:
black `#090909`, red `#c8102e`, off-white `#f4f2ee`, muted `#767676`. Type: Hanken Grotesk for
text, Cormorant italic for headlines' serif beats, Alex Brush for the script line.

## The name
Three spellings are in use: `VOICE` on the website and as the wordmark; `Voice` in the origin
specification, `voice/CLAUDE.md` and the glossary ("Voice, the system, when it acts"); `voice` in
the product's docs, the repository and service names. Until decided: wordmark and website `VOICE`,
prose about the system `Voice`, code, paths and service names `voice`. Never "Ankka Voice" in
public; that is the specification's working title.

## Where the two registers disagree (open, 2026-10-19)
The website was written in May 2026, before the product's principles. Lines that go past
`voice/docs/limitations.md` and principles 1 and 10:
- "binds the representatives to act on it": nothing binds anyone; representatives record what they do.
- "It will be on your MP's desk by Friday" and "23 people have raised safety on the 36 this month":
  a promise of action and a count without method or caveat.
- The MP dashboard with 1,284 conversations and trend arrows: illustrative numbers that read as a
  population claim. The specification says any count in sample UI is illustrative, never a claim.
- "thousands of real conversations ... in real time": the pilot is one area, invited participants,
  synthetic data.
Keep the register; change the claims. Tracked in `roadmap.md`.
