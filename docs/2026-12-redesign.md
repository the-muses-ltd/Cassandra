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

## 2. What changed, and why

### The copy

- **It starts with the reader's problem, not ours.** The opening is one
  sourced fact: of the 980,589 people who opened a Harvard or MIT course on
  edX in 2017–18, about 3 in 100 passed (Reich and Ruipérez-Valiente,
  *Science*, 2019, table S3). Free courses are abundant; finishing one is
  rare. The page is a method for finishing.
- **The method now teaches how to study.** Six steps: write a goal you can
  check, choose one whole course and finish it, test yourself instead of
  rereading, study little and often, use an AI assistant as a tutor, make
  something and show it to people. Steps 3 and 4 rest on the two techniques
  rated most effective in Dunlosky and colleagues' review of ten study
  techniques; the page links his free summary in *American Educator*.
- **Worked examples instead of adjectives.** Vague goals are crossed out and
  rewritten ("learn to code" becomes "build a one-page website for a friend's
  shop by March"). The two AI prompts use the same example, so the page
  reads as one person working through the method.
- **Every factual claim has a source the reader can open**, and the two that
  need one carry a footnote.
- **The list is shorter and every entry says what costs money.** Six courses
  and two tools, down from twelve. Dropped: VOA Learning English (stopped
  publishing), Kaggle Learn (run by Google), Teach Yourself CS (not free end
  to end), and three free resources that duplicated others (The Odin Project,
  MDN, Project Gutenberg). Added: Anki and The Learning Scientists' posters,
  because steps 3 and 4 need them.
- **The organisation's story moved to the end**, in three sentences.
- No em dashes, no "genuinely", no lists of three for rhythm, no proverb.

### The design

The page is set like a page from a school exercise book, because that is
what it is: a worked method you follow with a pen.

- **Paper and ink.** Blue-black type on off-white paper, and a red margin
  rule down the full length of the page.
- **Red is the teacher's pen.** Step numbers hang in the margin like question
  numbers. The title is underlined twice. Vague goals are struck through.
- **Blue is for things you act on**: links, and the blanks in the prompts.
- **Prompts are ruled index cards**, with the rules drawn to the line height
  so each line of type sits on a rule.
- **The course list is a register**: ruled rows, no boxes.
- **Focus looks like a highlighter**: yellow, with a dark bar beneath.
- Removed: the gradient headline, glow backgrounds, pill buttons, eyebrow
  labels, drop cap, timeline circles, cards with shadows, gradient border,
  and the fish icons. The page has no images and no icons other than the
  favicon (ruled paper, red margin, red tick).

### The stack

Unchanged: one self-contained HTML file in `site/`, system fonts only, no
JavaScript, no external requests, published by Netlify with no build step.
The stack was not the problem; what it rendered was. The page is 21 KB
(7 KB gzipped).

### Accessibility

- Contrast (WCAG 2.2): body ink 15.8:1 on paper (14.8:1 dark), secondary
  text 7.4:1 (8.3:1), red 6.0:1 (7.7:1), link blue 7.8:1 (8.7:1). Every text
  colour passes AA; most pass AAA.
- axe-core 4.10 (WCAG 2.0–2.2 A and AA, plus best practice): no violations on
  either page, light and dark, at 390 and 1440 px wide. It could not compute
  contrast for text over the ruled cards, so that was checked by hand
  (16.3:1 ink, 8.1:1 blue).
- One `h1`; sections in `h2`; each step an `h3` whose number is part of the
  heading text ("Step 1: …" to a screen reader).
- A skip link to the method; visible focus on every link; struck-out goals
  carry hidden "Instead of … write …" text for screen readers.
- No images, so no alt text is needed; decorative arrows are `aria-hidden`.
- Print: a five-page A4 handout with link addresses printed after each link.
- html-validate 8.24, recommended rules (with its lowercase-doctype style rule
  turned off; `<!doctype html>` is valid): no errors.

## 3. Every link on the new page, checked on 5 December 2026

Each link was opened in a browser (Chromium); all returned HTTP 200. "Free"
was checked against the provider's own pages, quoted below.

| Link | What the page says | What the provider's page says |
|---|---|---|
| [Khan Academy](https://www.khanacademy.org/) | Maths, science, computing and economics; instant feedback; non-profit; free for learners | Course list: Math, Science, Computing, Economics and more. "get feedback right away". "Free for learners and teachers". "Khan Academy is a nonprofit". |
| [OpenStax](https://openstax.org/) | Peer-reviewed textbooks for college and university courses; Rice University non-profit; read online or download | "NONPROFIT · RICE UNIVERSITY". "Read on any device or download a resource." Subjects page: "Peer-reviewed + Openly licensed. 100% free." |
| [MIT OpenCourseWare](https://ocw.mit.edu/) | Notes, exams and videos from 2,500+ MIT courses; no sign-up | "Free lecture notes, exams, and videos from MIT. No registration required." "more than 2,500 courses". |
| [CS50x](https://cs50.harvard.edu/x/) | Eleven weeks; C, Python, SQL, web; free CS50 certificate at 70%+; free edX account to submit; verified certificate sold, choose audit | "eleven weeks of material"; "create an edX account" to submit. [Certificate page](https://cs50.harvard.edu/x/certificate/): "at least 70% on each of this course's problem sets as well as its final project … free CS50 Certificate". [FAQ](https://cs50.harvard.edu/x/faqs/): "A verified certificate, which you can purchase from edX"; "There is a 'free' or 'audit' option which requires no payment." |
| [freeCodeCamp](https://www.freecodecamp.org/) | Web development, Python, databases; charity; everything free including certifications; five projects each | "We're a 501(c)(3) public charity." "Every aspect of freeCodeCamp is 100% free. The courses, the projects, and even the certifications." "build its 5 certification projects". |
| [BBC Learning English](https://www.bbc.co.uk/learningenglish/) | Lessons by level; *6 Minute English* weekly | "Start here: Choose your level". "We have a new episode of these programmes every week": *6 Minute English* among them. |
| [Anki](https://apps.ankiweb.net/) | Free on Windows, Mac, Linux and Android; iPhone app $24.99 in the US | "The free computer version is available for all major platforms." "AnkiDroid for Android is free". "AnkiMobile is the official iOS app and all purchases help fund Anki's development." [App Store (US)](https://apps.apple.com/us/app/ankimobile-flashcards/id373493387): $24.99. |
| [The Learning Scientists](https://www.learningscientists.org/downloadable-materials) | Free posters and slides on six strategies, from cognitive psychology, many languages | "Six Strategies for Effective Learning": posters, slides, "posters in other languages"; "based on research from cognitive psychology". |
| [CS50 communities](https://cs50.harvard.edu/x/communities/) | Free help forums | "CS50 has official communities on Discord, Ed, Facebook, … Reddit, Slack …" |
| [freeCodeCamp forum](https://forum.freecodecamp.org/) | Help forum | The forum's home page. |
| [The MOOC pivot (MIT copy)](https://dspace.mit.edu/handle/1721.1/136215) | 30,650 of 980,589 passed in 2017–18 | Table S3, "Participants" 2017–18: 980,589, completions 30,650, 3.13%. Read in the [postprint](https://webs.um.es/jruiperez/papers/journals/2019_Science_MOOCPivot_postprint.pdf). The MIT page lists the same PDF; a direct download from it was rate-limited (HTTP 429) on a second visit. |
| [Dunlosky, American Educator](https://www.aft.org/ae/fall2013/dunlosky) | Ten techniques; testing and spacing on top; rereading and highlighting did little; spaced beats massed for the same time | "reviewed the efficacy of 10 learning strategies"; "We rated two strategies—practice testing and distributed practice—as the most effective"; rereading and highlighting "have not fared so well"; spaced practice wins "even if they use the same amount of time". |
| [The Muses](https://the-muses.org) | A non-profit working to remove economic barriers to education | Site: "OPEN SOURCE · NON-PROFIT · FOR EVERYONE". [GitHub organisation](https://github.com/the-muses-ltd): "a non-profit organisation that is aimed at addressing the economic barriers to education". |
| [GitHub issues](https://github.com/the-muses-ltd/Cassandra/issues), [licence](https://github.com/the-muses-ltd/Cassandra/blob/master/LICENSE) | | Both open. |

Named but not linked: Claude, ChatGPT and Gemini, said to have free plans.
Their pricing pages ([Claude](https://claude.com/pricing),
[ChatGPT](https://chatgpt.com/pricing),
[Gemini](https://gemini.google/subscriptions/)) each list a $0 plan. Gemini's
app says "Gemini is AI and can make mistakes", the basis for "They make
mistakes".

### Considered and left out

- **OpenLearn** (The Open University): a strong fit, but its pages sit behind
  a bot check that blocked automated access, so it could not be verified for
  this change. Worth a human check and a one-line addition.
- **The Odin Project**, **MDN Learn**, **Project Gutenberg**: free and fine,
  but they overlap freeCodeCamp or are not courses. Cut to keep the list short.
