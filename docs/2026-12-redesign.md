# December 2026: rewriting and redesigning the page

The August 2026 page had the right idea (one page that teaches the method)
but read as machine-made: stock visual effects, padded copy, and resource
notes that were vague, out of date or wrong. This record lists what was wrong,
line by line, so the rewrite can be judged against it.

Everything below was checked on **5 December 2026** against the live page,
<https://cassandraedu.netlify.app>, which was byte-for-byte the `site/index.html`
on `master` (Netlify adds one HTML comment).

Screenshots of the August page: [`screenshots/2026-12/`](screenshots/2026-12/)
(`before-*`).

## 1. Audit of the August page

### What made it look generated

1. **Gradient text.** The headline's last word, "free.", was filled with a
   teal-to-gold gradient (`background-clip: text`). This is the single most
   common AI landing-page effect.
2. **Glow blobs.** Two radial gradients, teal and gold, washed over the top of
   the page.
3. **Pill buttons** with drop shadows for the four contents links.
4. **Eyebrow labels** over every heading: letter-spaced, uppercase, numbered
   ("01 · THE TURN", "04 · THE HORIZON").
5. **A drop cap** on the first paragraph.
6. **A timeline**: numbered circles with a gradient fill, strung on a vertical
   line.
7. **Cards** for every resource: rounded corners, shadow, lift on hover, and a
   "↗" after each name.
8. **A gradient-bordered panel** around the closing section.
9. **Ornament**: fish icons between fading hairlines, used three times.
10. **The default palette**: teal and gold on cream, serif body with small
    tracked-out sans labels.
11. **Phone layout faults**: the masthead broke over two lines ("A PROJECT OF
    THE / MUSES"), and the proverb left "day." alone on a line.
12. **Length before use**: 1,173 words and 7,559 px tall on a 390 px phone.
    The method started almost two screens down; the resources started five
    screens down.

### What made it read as generated, line by line

| Where | Line | Problem |
|---|---|---|
| Lede | "We retired it, happily, because the world stopped needing it. What you still need fits on one page. This is that page." | About the site, not the reader. "This is that page" is a flourish with no information in it. |
| Contents | "Why we stopped · The method · The short list · What's next" | Two of four entries are about the organisation. |
| Centrepiece | "Give a person a fish and you feed them for a day. Teach a person to fish…" | The most worn proverb about teaching, set large with an icon. It adds nothing the page doesn't say. |
| Labels | "The turn", "Teach yourself to fish", "The anchors", "The horizon" | Invented metaphors used as decoration. |
| Throughout | "genuinely hard", "genuinely simple", "genuinely skilled" | The same intensifier three times, asserting sincerity instead of showing it. |
| Why | "In 2026, discovery is solved." | Sweeping, with nothing behind it. |
| Why | "That's the good news of this decade." | Filler. |
| Method | "a goal, not a subject", "a plan, not answers", "things, not notes", "a mission, not … a marketing funnel", "marketing, not education" | Five "X, not Y" constructions. The rhythm turns into a tic. |
| Method | "the closest thing to a personal academic advisor most people will ever get at no cost" | Puffery for AI products. |
| Method | "real, vetted and durable"; "proves your skill, attracts feedback, and marks your progress"; "in seconds, in your own language, adjusted to your situation" | Lists of three used for cadence rather than content. |
| Method | "in most fields a portfolio now outweighs a paid certificate" | Unsupported, and false in licensed fields such as nursing or accounting. |
| Method | "Public work compounds." | Buzzword. |
| Method | "learning alone is the hardest way to learn" | Unsupported. |
| Method | "subject subreddits, and Discord study groups" | Vague: no names, no links. |
| Method | (missing) | A page called "how to learn" never said how to study. Testing yourself and spacing practice out, the two techniques with the strongest evidence, were not mentioned. |
| List intro | "has been free for a decade or more and will very likely stay that way" | No dates or sources for any entry. |
| CS50x | "The best first computer science course in the world" | Superlative. |
| CS50x | "the optional certificate costs money; skip it" | **Wrong.** CS50 gives a free CS50 Certificate to anyone who scores at least 70% on every problem set and the final project. Only the edX verified certificate costs money. |
| Khan Academy | "A nonprofit, free forever by charter." | "By charter" is invented. Khan Academy's site says it is a nonprofit with a mission of free education; it mentions no charter. |
| BBC Learning English | "Daily lessons at every level, from one of the most trusted names in broadcasting." | BBC Learning English says it publishes new episodes **every week**, not daily. The rest is puffery. |
| VOA Learning English | "News read slowly in graded English; ideal daily listening practice." | **Dead.** The daily news programme *As It Is* last published on 12 March 2025, and the podcast on 31 March 2025. |
| Kaggle Learn | (whole entry) | Run by Google. It fails the page's own bar in CONTRIBUTING.md (non-profit, university, public broadcaster or community project). Its page now opens with Google AI-agent courses. |
| Teach Yourself CS | "One honest page mapping a full CS education from free and library materials." | The guide itself says some of its books are not free and suggests buying used copies. It was written by two people and last overhauled in May 2020. |
| MDN | "The web's own manual" | Puffery. |
| Closing | "Decades of research say this is the most effective way humans learn. In the most famous study…" | An appeal to unnamed research. The study (Bloom, 1984) is neither named nor linked. |
| Closing | "which is exactly why it's worth our effort, and why this page is all the directory we'll ever maintain again" | Grandstanding about the organisation. |
| Footer | "Free access to education for all." / "No cookies, no tracking, no build step, no dependencies." | A slogan, then build details a learner has no use for. |

### Links on the August page

All 15 external links opened (HTTP 200 in a browser) on 5 December 2026. Being
reachable and being right are different things. One resource was dead in
practice (VOA), one broke the page's own rules (Kaggle), one was not free end
to end (Teach Yourself CS), and three descriptions were wrong (CS50, Khan
Academy, BBC).
