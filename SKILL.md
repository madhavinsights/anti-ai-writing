---
name: anti-ai-writing
description: Use whenever writing, rewriting, or editing prose that a person will read as their own or publish (articles, posts, emails, docs, copy, summaries, Wikipedia text, edit summaries). Applies a checklist of known LLM-writing tells (generic significance padding, AI vocabulary, negative parallelisms, rule of three, hedging disclaimers, vague attributions, Markdown leakage, fake citations) so the output reads as specific, plain, human writing. Also use to audit a draft for AI tells. Sources - Wikipedia:Signs of AI writing (WikiProject AI Cleanup) plus editorial guides to AI slop (rhythm, openers, closers, em dashes).
---

# Anti-AI writing: avoid AI writing signs

Main source: Wikipedia's field guide "Signs of AI writing" (WikiProject AI Cleanup), as read in December 2026. Rhythm, opener, closer and tone tells (section 3b) come from other editorial guides listed in `references/more-tells-from-the-web.md`. Those lists are informal and less rigorous than the Wikipedia page. Lists drift as models change. Treat the word lists as examples of a pattern, not a closed set.

## The core idea

LLMs regress to the mean. They swap rare, specific facts for common, positive, generic statements that fit any subject. The result is text that is **simultaneously less specific and more exaggerated**. Every rule below is a symptom of that one problem.

So the fix is never a word swap. The fix is to **replace the generic claim with a specific fact**, or **delete the sentence** if no specific fact exists. If you only reword a tell, you hide it and leave the real problem (unsupported or empty content) in place.

## Workflow

1. Draft with specifics first: who, what, when, where, how many, according to which named source.
2. Run the scan below. For each hit, either substitute a concrete fact or cut.
3. Check mechanics: formatting, markup, citations (see "Mechanics").
4. Do not add errors or quirks to look human. Do not claim a draft is "undetectable".

## 1. Content: what to cut or make concrete

**Significance and legacy padding.** Do not announce that something matters, symbolizes, or reflects a broader trend. Watch for: stands/serves as, is a testament/reminder, pivotal/crucial/vital/key role or moment, underscores/highlights its importance, reflects broader, enduring/lasting/ongoing, setting the stage for, marks a shift, key turning point, evolving landscape, focal point, indelible mark, deeply rooted, forms part of the wider. Also applies to dull subjects like etymology or population figures. Also cut hedged preambles that admit low importance and then claim importance anyway.
- Write the fact that made it significant, or nothing.

**Claims that a topic "has shaped discussions".** Cut "has shaped/sparked conversations/debate about X, Y, and Z" and "contributed to wider discussions about…". Name who said what, or drop it.

**Notability and media-coverage padding.** Do not list outlets or classify sources ("independent coverage", "regional media", "trade publications", "featured/profiled in") to prove importance. Say what the source reported. Never attribute your own analysis to a source.

**Identification by primary or tertiary sources.** Avoid "his website identifies him as", "the database lists", "his CV records", "his parliamentary biography records". State the fact directly and cite it.

**Online presence filler.** Cut "maintains an active social media/digital presence".

**Superficial -ing analysis.** Do not end a sentence with a tacked-on participle phrase that interprets significance: highlighting…, underscoring…, emphasizing…, ensuring…, reflecting…, symbolizing…, contributing to…, fostering…, encompassing…, enhancing…, aligning/resonating with… Either the source says it (attribute and cite it) or it is your opinion (cut it).

**Vague connection wording.** Replace "associated with / connected to / in connection with / in association with" with the actual relationship. Not "became associated with music education in X". Write "taught violin at X from 1980".

**Vague attributions and fake consensus.** Avoid "experts argue", "industry reports", "observers have cited", "some critics say", "several publications" when one or two sources exist. Name the person or outlet. Do not imply a list continues ("such as…") unless the source says so.

**Formulaic "Challenges / Future outlook" endings.** Do not close with "Despite its X, Y faces challenges… Despite these, …" or a speculative upbeat outlook. Add a challenges section only if sources discuss specific challenges. Also avoid a default "Awards and recognition" or "Legacy" section when there is nothing concrete to put in it.

**Biology and place boilerplate.** Do not pad species or location articles with ecosystem importance, conservation status you do not know, or "preservation is vital" lines.

**Hedging disclaimers about sources.** Do not write: "specific details are limited/scarce", "not widely documented/available", "in the provided sources", "based on available information", "maintains a low profile", "keeps personal details private". If you could not find something, say that to the user in chat, not inside the text. Do not speculate about what the missing information "likely" is.

**Corrective framings (2026 pattern).** Avoid: "X should be treated as speculative/symbolic **rather than** definitive", "the available information does not establish…", "should not be confused with…" as filler. Use only if a source actually warns it.

**Old-model leftovers.** No knowledge-cutoff statements ("as of my last update"). No didactic "it is important to note" safety or jurisdiction caveats. No promotional or travel-guide voice: nestled, in the heart of, boasts, rich, vibrant, groundbreaking, renowned, diverse array, commitment to, natural beauty.

## 2. Language and grammar

**AI vocabulary.** One word is fine. Clusters are the tell. Avoid dense use of: additionally (esp. sentence-initial), align with, boasts (for "has"), bolstered, crucial, deep dive, delve, emphasizing, enduring, enhance, foster/fostering, garner, highlight (verb), interplay, intricate/intricacies, key, landscape (abstract), meticulous(ly), pivotal, robust, showcase, tapestry (abstract), testament, underscore (verb), valuable, vibrant.

By era, the page reports:
- 2023 to mid-2024 (GPT-4): the list above, especially delve, tapestry, testament, intricate, meticulously.
- Mid-2024 to mid-2025 (GPT-4o): align with, enhance, fostering, highlighting, showcasing, underscore, vibrant.
- Mid-2025 to mid-2026 (GPT-5): emphasizing, enhance, highlighting, showcasing, plus the notability padding above.
- Mid-2026 on (GPT-6, flagged unreliable source): challenge, clearer, dependable, echoed, foster, leverage, matters, multifaceted, practical, prioritize, quietly, steady, universally; short sentences, heavy comma and period use.
- Grok: causal, empirical, correlate; keeps overusing underscore.

Do not assume synonyms of these words are also bad. Context counts ("underscore" can mean the character).

**Copula avoidance.** Prefer plain "is/are/has" over "serves as, stands as, marks, functions as, represents, boasts, features, offers, maintains, refers to". Write "X is the exhibition space", not "X serves as the exhibition space". Write "has four galleries", not "features four galleries". Do not open a lead with "X refers to…" when you can say what X is.

**Negative parallelism.** Avoid "not only X but also Y", "it's not just X, it's Y", "not X, but Y", "no X, no Y, just Z", and the reversed "Y rather than X". State Y. Use a contrast only when someone actually claimed X.

**Rule of three.** Do not default to triplets (adjective, adjective, adjective; phrase, phrase, and phrase). List the items that exist, however many. Triplets are especially suspect in short places like summaries.

**Lead sentences that treat a topic title as a proper noun.** Avoid "Historic churches of Lamont County refers to the…" Write a normal sentence about the churches.

**Plain-word defaults.** Human Wikipedia writing uses more of: simple "is/has" phrases, wrote/moved/used/tried/died, superlatives where a source supports them, and ordinary qualifiers (very, perhaps, tends to). Prefer these over authored/relocated/utilized/attempted/passed away, and over wordy openers ("in order to", "as a result of", "the fact that") only when they add nothing. Do not hedge everything, and do not flatten everything.

## 3. Style and formatting

- Sentence case in headings, not Title Case.
- Do not bold phrases in running prose. No stray asterisks.
- No inline-header bullet lists ("**Label**: text") unless the format truly calls for a list.
- Correct heading levels. No level-1 title inside the body. Do not use several level-1 headings.
- No emoji in headings or list items. No emoji in edit summaries, comments, or user pages.
- Use straight quotes and apostrophes when the target venue uses them (curly quotes are a tell on Wikipedia).
- Do not use section headings for short comments.

## 3b. Rhythm, openers, closers, and tone (wider web sources)

Full list with sources and caveats: `references/more-tells-from-the-web.md`. The ones to apply every time:

- **Rhythm:** vary sentence and paragraph length. Avoid staccato fragments for drama ("Rankings vanished. The client called."), runs of one-line paragraphs, self-posed question and instant answer ("The result? Devastating."), and anaphora runs.
- **Em dashes:** use sparingly. Heavy or stacked dashes are a commonly cited tell, though the evidence is mixed and humans use them too. Prefer commas, colons, or full stops.
- **Openers:** no scene-setting ("In today's rapidly evolving…"), no throat-clearing ("Here's the thing", "Here's the kicker", "It turns out"), no restating the question, no meta-announcements ("Let's dive in", "In this section we'll…").
- **Filler transitions:** cut "It's worth noting", "Importantly", "Notably", "That being said", "At its core", and stacked "Moreover… Furthermore…".
- **Emphasis crutches:** cut "Let that sink in", "Make no mistake", "Full stop", "Here's what most people miss", and intensifiers like really, truly, incredibly, inherently, undeniably.
- **Argument moves:** no reframe-as-revelation ("What if X isn't Y but Z?"), redemption arcs, reflexive both-sides ("While X is true, Y is also important"), "This matters because…", invented labels for ordinary ideas, or stakes inflation.
- **Tone:** no flattering validation ("You're not wrong to feel that way"), customer-service sympathy, uniform enthusiasm, or performed candor ("I'll be honest").
- **Closers:** no recap of the section, no "In conclusion / Ultimately", no uplifting or moralizing wrap-up, no "only time will tell", no engagement bait. End on the last useful fact.
- **Specificity:** name the person, brand, number, or date. Cut unnamed proof ("top athletes", "studies show"), filler nouns (ecosystem, framework, dynamic), and stock business verbs (unlock, leverage, move the needle, lean into, seamless).
- **Point of view:** include at least one concrete first-hand detail or a real stance. Hollow test: if deleting a sentence loses nothing, delete it.

## 4. Text addressed to the user left in the output

Never leave in the deliverable: "Certainly!", "Of course!", "I hope this helps", "Here is a Wikipedia-style article", "Would you like me to…", "let me know", "verify before publishing", offers to help submit or post it, hidden prompt or instruction comments, bracket placeholders (`[Year]`, `[Founder Names]`, `(Add your URL here)`, `Evidence to be supplied`), date placeholders (`2025-XX-XX`), or URL placeholders (`example.com/source1`, `INSERT_SOURCE_URL`). Do not write "Reviewer note", "submission statement", or notability self-justification inside a draft.

## 5. Mechanics

Read `references/more-tells-from-the-web.md` for the full rhythm, opener, closer, tone, and fiction lists (fiction has its own stock names and props).

Read `references/wikipedia-and-citations.md` when the text is for Wikipedia or contains citations, or when you add edit summaries, talk-page comments, or user-page text.

Short version:
- No Markdown in wikitext: no `**bold**`, `#` headings, `---` dividers, `[text](url)` links, or triple-backtick blocks.
- No leaked chatbot tokens (`contentReference[oaicite:…]`, `turn0search0`, ↩ in footnotes).
- Strip `utm_source=chatgpt.com`, `utm_source=openai`, `utm_source=copilot.com`, `referrer=grok.com` from URLs.
- Cite only sources you have actually opened. Never invent references. Check every URL, DOI, and ISBN. Book citations need real page numbers.

## 6. Self-check before sending

1. Does every "significance" sentence carry a concrete fact? If not, cut it.
2. Search the draft for "-ing" tails, "associated with", "not only/just", "rather than", "serves as", "boasts", "experts", "challenges".
3. Count triplets. Count AI-vocabulary words. More than a couple per page means rewrite.
4. Any hedging about sources or missing information inside the text? Move it to your message to the user.
5. Any placeholder, preamble, or markup leakage? Remove.
6. Are all sources real, opened, and attributed accurately?
7. Check rhythm and framing: count em dashes, one-line paragraphs, and fragment runs. Check the first and last sentences for throat-clearing, recaps, and uplift.
8. Read it aloud. If a sentence could be pasted into an article about a different subject, it is too generic. Rewrite it.

## What not to do

- Do not "humanize" by inserting typos, slang, or random quirks.
- Do not treat a single hit as proof of anything. These signs are probabilistic, and humans also use many of them.
- Do not treat perfect grammar, formal register, or a casual and formal mix as AI signs. The source page lists these as unreliable indicators.
- Do not trade one tell for its neighbour (for example, replacing "delve" with "dive"). Fix the content.
