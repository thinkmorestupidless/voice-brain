# People

Who is involved in VOICE and what each owns. Both are public; the website already names the
project's contact. No contact details here beyond what the repos carry.

*As of 2026-10-19.*

| Person | Role | Owns |
|---|---|---|
| Trevor Burton-McCreadie | leads the technical build | the `voice` repository: the service, the interface, the features, the specs; the deployment of both repos; the platform it runs on (`ankka`, `ankka-reasoning`, mapped in `ankka-brain`) |
| Lee Maddox | copywriter and co-creator | the words: the website's copy, the wordmark's voice, the tone of voice in `tone-of-voice.md`; a say in what VOICE promises |

## How work divides
- A change to what the product does starts in `voice/specs/` and ends in `voice/docs/`. Trevor.
- A change to what the public reads starts with Lee and lands in
  `voice-website/content/themes/voice/home.hbs` or in Ghost's editor.
- A claim on the website about what the product does is checked against `voice/docs/product.md`
  and `voice/docs/limitations.md` before it ships. Both.
- A word that a feature step uses is settled in `voice/GLOSSARY.md`, one sense each, with the
  words to avoid. Interface text and website copy use the same words for the same things, or say
  in `tone-of-voice.md` why not.

## Not yet involved
No representative, reviewer or operator is a real person yet: the demonstrator runs with a
simulated representative and synthetic participants (`voice/docs/product.md`). The website's
third call to action asks for developers, designers, donors and believers; none is listed here
until one joins.
