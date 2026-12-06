# Wikipedia-specific and citation tells

Load this when producing Wikipedia text, wikitext, citations, edit summaries, talk-page comments, or user-page text. Source: Wikipedia:Signs of AI writing.

## Wikitext and markup

Avoid:
- Markdown bold (`**x**`), `#` headings, `---` or `----` dividers, `[url](text)` links. Use wikitext: `'''bold'''`, `== Heading ==`, `[[wikilink]]`, `[https://… label]`.
- Triple-backtick code fences, especially labelled "wikitext".
- Leaked citation internals, such as `contentReference[oaicite:1]`, `turn0search0`, or the ↩ character after footnotes.
- Nonexistent categories and nonexistent templates.
- Pre-placed maintenance templates that should not be there: `{{AfC submission|d}}` (a pre-declined draft), `{{Short description}}`, `{{Use mdy dates}}`, `{{BLP sources}}`, protection tags. Do not add these on your own.
- Infobox comments like `<!-- Add if available with citation -->` that are not the template's own boilerplate.
- Hidden comments (`<!-- … -->`) holding prompts, instructions, or notes to the user.
- Level-1 headings in the body; Title Case headings; "X and Y" headings by default; an automatic "Awards and recognition" section.

## Citations

- Cite only sources you have opened and read. Never confabulate.
- Every URL must resolve. Several dead links in a new draft that are not in the Internet Archive is a strong tell.
- Every DOI must resolve to the cited paper. Every ISBN must pass its checksum. A DOI that points at an unrelated paper is a tell.
- Book citations need page numbers (and a link to an online copy when one exists). Check that the page actually supports the claim.
- Remove tracking parameters: `utm_source=chatgpt.com`, `utm_source=openai`, `utm_source=copilot.com`, `referrer=grok.com`.
- Use reference reuse correctly (`<ref name="x" />`, not repeated broken syntax after every sentence).
- Every named reference defined in `<references>` must be used in the body, and every named reference used must be defined. Do not use stray quote marks in names (`name=\"x\"`).
- No placeholders: `|access-date=2025-XX-XX`, `url=URL`, `example.com/source1`.
- Do not use a citation to claim importance ("featured in", "profiled by"). Use it to support a fact.

## Edit summaries

AI edit summaries follow rigid templates. Write like a person instead: short, concrete, about the content changed.

Avoid:
- Canned assurances of compliance: "ensured adherence to Wikipedia guidelines", "neutral/encyclopedic tone", "improved verifiability, neutrality, clarity, flow", "in compliance with the Manual of Style". Words to watch: refined, enhanced, enriched, streamlined, revised.
- Procedural statements about what was kept or avoided: "while preserving…", "retained…", "avoided…", "ensuring…", "aimed to…".
- Emphasis on sourcing instead of content: "added sourced information", "added verified content", "improved attribution", "with independent/secondary sources".
- Itemized parameter and template names with markup (`image_size`, `|url=`), and "added inline citations/internal links".
- "Addressed reviewer feedback" boilerplate after an AfC decline.
- First-person chatbot narration, emoji, bold, Markdown, or chatbot preambles ("Here is a concise summary").

Prefer: "Added 2019 debut album and chart position", "Fixed birth year per Smith 2004, p. 12", "ce".

## Talk-page, AfD, and noticeboard comments

LLM-written comments tend to:
- Quote policy wrongly or cite shortcuts that do not exist. Cite only shortcuts you have verified.
- Use titled sections, Markdown, or level-2/3 headings in a short comment.
- Sound like customer service: "I have carefully reviewed", "apologies for any inconvenience", "please point out specific issues and I will resolve them".
- Downplay AI use, ask critics to tell the writer what to fix, or dismiss concerns as speculation.
- Transclude maintenance banners each time they mention one.

Write the argument in plain prose, in your own voice, with specific diffs or sources.

## User pages

Avoid the canned format: "Welcome To My User Page!", "About Me", "My Interests", "Let's Connect!", emoji bullets, and `**bold**` in Markdown.

## Notes on provenance

- A text edit made before 30 November 2022 cannot be AI-written. Style consistent with a person's pre-2022 edits points to a human.
- A person should be able to explain their editorial choices and fix a wrong link. If you cannot back a claim with a source you have read, do not include it.
- When you assist with Wikipedia text, tell the user which parts are machine-drafted so they can verify every claim before posting.
