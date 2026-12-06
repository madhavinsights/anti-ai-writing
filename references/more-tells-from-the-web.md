# More tells, collected from the wider web

These supplement the Wikipedia-derived checklist in `SKILL.md`. They come from informal editorial lists and explainers, not controlled studies, so treat each as a probabilistic pattern. Some are already fading in newer models. The common thread is the same as in the main skill: generic, safe, symmetrical text with no specific content.

Sources (read December 2026; all are opinion or marketing-side guides unless noted):
- SutroYaro anti-slop guide: https://cybertronai.github.io/SutroYaro/tooling/anti-slop-guide
- "tropes.fyi" gist (ossa-ma): https://gist.github.com/ossa-ma/f3baa9d25154c33095e22272c631f5a1
- "Current AI Tells" (Substack, E. H. Prybylski): https://ehprybylski.substack.com/p/current-ai-tells
- Momentic Marketing, "avoid AI slop": https://momenticmarketing.com/blog/avoid-ai-slop
- Decrypt, "The 5 biggest tells…": https://decrypt.co/348923/5-biggest-tells-something-written-ai
- Grammarly, common AI words: https://www.grammarly.com/blog/ai/common-ai-words/
- Charlie Hills, "AI slop" (Substack): https://charliehills.substack.com/p/ai-slop
- Plus AI, overused ChatGPT words: https://plusai.com/blog/the-most-overused-chatgpt-words
- Search-result summaries about em dashes: Rolling Stone, NCC Group "Unmasking Techno-Sophists", McGill OSS

Not covered here because the page was unreachable: a Towards Data Science piece on detecting slop without a model (HTTP 403).

## Rhythm and sentence shape

- **Uniform rhythm.** Sentences and paragraphs of similar length and the same even tone. Vary them, and let some run long.
- **Staccato fragments for drama.** "Traffic dropped 40%. Rankings vanished. The client called." Also fragments like "He published this. Openly. In a book."
- **One-line paragraphs used again and again** for emphasis, and paragraphs that end on a punchy one-liner.
- **Self-posed question, instant answer.** "The result? Devastating." "The kicker? It's that."
- **Three same-length sentences in a row**, and paragraphs that open with "So,".
- **Anaphora runs.** "They assume that… They assume that… They assume that…"
- **Em dashes.** Heavy use, especially several in one sentence, is widely cited. The evidence is mixed: humans use them too, some reports say newer models use fewer, and many "—" constructions could be commas. Count them, but do not treat them as proof. A safe rule is to use at most an occasional dash, and prefer commas, colons or full stops.
- **Arrows and symbols in prose.** "Input → Processing → Output", Unicode arrows, curly quotes (see also the main skill on quotes).
- **Rigid skeleton.** Intro, bullet list, conclusion, or "First… Second… Third…", or "Phase 1… Phase 2…" labels, or a listicle disguised as prose ("The first wall is… The second wall is…").

## Openers, transitions, and signposting

- **Scene-setting openers.** "In today's rapidly evolving…", "In the fast-paced world of…" (one source in the search results did not list the second phrase, so treat it as a likely rather than confirmed tell).
- **Throat-clearing.** "Here's the thing:", "The uncomfortable truth is", "It turns out", "Here's the kicker", "Here's where it gets interesting", "Here's the key takeaway", "The most important thing is".
- **Restating the question** before answering it. Rhetorical-question openers ("What does this mean for you?").
- **Fake reveals and exclusivity.** "Here's what they haven't told you", "what most people miss".
- **Manufactured entrances.** "This is where X comes in."
- **Meta-announcements.** "In this section, we'll look at…", "As mentioned earlier…", "Let's dive in", "Let's unpack this", "Let's break this down".
- **Filler transitions.** "It's worth noting that", "It's important to note" (also mid-text, not only as an opener), "Importantly,", "Interestingly,", "Notably,", "That being said,", "At its core,", "To put it simply,", "From a broader perspective,".
- **Stacked formal connectives.** "Moreover… Additionally… Furthermore…" in sequence. Transitions that are always smooth and never abrupt.
- **"No fluff."** as a stock opener.
- **"Imagine a world where…"** and **"Think of it like a highway system for data"** (patronizing analogy).

## Emphasis and drama

- Emphasis crutches: "Let that sink in.", "Make no mistake", "Full stop.", "Sit with…", "X is doing a lot of work."
- Intensifiers that add nothing: really, incredibly, truly, inherently, undeniably. "Magic adverbs": quietly, arguably.
- False vulnerability and performed candor: "I'll be honest", "This is not a rant; it's a diagnosis."
- Dismissive certainty: "The truth is simple", "History is unambiguous."
- Stakes inflation: "will define the next era of…".
- False binary: "Half of you will call this genius, half slop."
- Fake casual quotes: inventing a line people "say".
- Heavy emotional weight or therapy-speak on mundane content.

## Argument moves

- **Reframe as revelation.** "What if rest isn't lazy, but necessary?" "And that's okay."
- **Redemption arc.** Every setback turns out to be a hidden lesson.
- **Both-sides by reflex.** Concede-then-balance ("While X is true, Y is also important"), the compliment sandwich ("X is a step in the right direction, but…"), and presenting both sides when no one asked.
- **"This matters because…"** announcing significance instead of showing it.
- **Historical-analogy stacking.** "Apple didn't build Uber. Facebook didn't build Spotify."
- **"From X to Y"** ranges with no real scale between the endpoints.
- **Invented compound labels** for ordinary ideas ("the supervision paradox", "workload creep").
- **Repeating one metaphor** through a whole piece.
- **Over-explaining context** the reader did not ask for.
- **Headline formula** "How to X without Y."

## Tone and reader address

- **Flattering validation.** "You're not wrong to feel that way." "You're not imagining it."
- **Customer-service sympathy.** "It's understandable that…", "please don't hesitate to reach out".
- **Uniform enthusiasm**, e.g. "We're thrilled to announce…", applied to everything.
- **Fake collaboration** ("Let's…") and **empathy openers** implying the brand "gets it".
- **Over-reassurance** that assumes how the reader feels.
- **No point of view.** No personal anecdote, no lived detail, no stance. A single concrete, checkable, first-hand detail does more than any word swap.

## Specificity failures

- Unnamed proof: "top athletes", "one mid-size ecommerce brand", "studies show", with no names.
- Precise-sounding details that cannot be checked.
- Generic filler nouns standing in for specifics: ecosystem, framework, dynamic, landscape.
- Stock business language: unlock, move the needle, seamless, scalable solution, game-changer/game-changing, cutting-edge, lean into, unpack, deep dive.
- Cliché idioms: smoking gun, a perfect storm, tip of the iceberg.
- Hedge words used as filler: generally speaking, broadly speaking, to some extent, tends to, arguably. (The main skill says ordinary qualifiers are normal in human writing. The tell is a pile of them, or one on every claim.)
- Sentences with confident wording and no information (semantic hollowness). Test: delete the sentence. If nothing is lost, it was hollow.

## Closers

- Recap of the section just read. Signposted conclusions: "In conclusion," "In summary," "To sum up," "Ultimately,".
- Safe or uplifting closers whatever the topic: "Only time will tell", "The future of X is bright", "growth happens at the edge of comfort".
- Circular closers: "And so we return to where we began."
- Moralising wrap-up.
- Engagement-bait sign-offs: "Anyway, curious what others think."
- "At the end of the day", "what it really comes down to", "When it comes to X,".

## Fiction only

- Stock names (Elara, Lyra, Mara, Holloway, Voss) and stock types.
- Intimacy described as "slow and unhurried", then interrupted every time.
- Recurring props: cracking knees, a journal hidden in a dead relative's trunk.
- Prose with no typos and very even grammar (weak evidence, since many people write cleanly).

## Caveats

- Several sources say these lists age fast. Newer models avoid last year's tells. Structure (symmetry, safety, no specific content) is a more durable signal than any fixed word list.
- Humans use all of these conventions too. Do not accuse anyone from one hit.
- Do not remove a tell and leave the emptiness underneath. Add the specific fact, the named source, the actual opinion, or cut the line.
