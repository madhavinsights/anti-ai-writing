# anti-ai-writing

A Claude Code skill that keeps writing specific, plain, and human. It encodes the known tells of LLM-written text so Claude avoids them when drafting or editing, and can audit an existing draft for them.

It covers:

- Content tells: significance and legacy padding, notability and media-coverage padding, vague "associated with" wording, weasel attributions, "Challenges / Future outlook" endings, hedging disclaimers about sources.
- Language tells: AI vocabulary by model era, avoidance of "is/are", negative parallelism, rule of three.
- Formatting tells: title-case headings, bold in prose, emoji, curly quotes, Markdown leakage.
- Leftovers: chatbot preambles, placeholders, tracking parameters such as `utm_source=chatgpt.com`.
- Citations: fabricated or unverifiable sources, bad DOIs and ISBNs.
- Wikipedia extras (in `references/`): wikitext, edit summaries, talk-page comments, user pages.
- Rhythm, openers, closers and tone (in `references/more-tells-from-the-web.md`): staccato fragments, em dashes, throat-clearing openers, reframe-as-revelation, flattering validation, recap closers, plus fiction-specific tells.

The core rule is that the fix is never a word swap. Replace the generic claim with a specific fact, or cut the sentence.

## Install

```bash
git clone https://github.com/madhavinsights/anti-ai-writing ~/.claude/skills/anti-ai-writing
```

Start a new Claude Code session. The skill loads when you ask Claude to write, rewrite, or edit prose, or to check a draft for AI tells.

## Author

**Madhav Kushwaha**, SEO and digital marketing consultant based in Nepal (technical SEO, AI SEO, AEO and GEO). Trainer at ODcrU Academy and TechAxis Institute.

- Website: [madhavkushwaha.com](https://madhavkushwaha.com)
- CV and portfolio: [madhav.info.np](https://madhav.info.np)
- Email: hi@madhavkushwaha.com

## Source and license

Based on Wikipedia's advice page [Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing) by WikiProject AI Cleanup, read in December 2026. That page changes often, and this skill is a paraphrased summary, not a mirror. Check the original for current guidance.

Additional tells are paraphrased from public editorial guides, each listed with its URL in `references/more-tells-from-the-web.md`. Those lists are informal and not controlled studies, and they age quickly.

Because it derives from Wikipedia content, this repository is licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). Credit: Wikipedia contributors, WikiProject AI Cleanup. Adapted and maintained by Madhav Kushwaha.

These signs are probabilistic. Humans use many of them too, and detectors have real error rates. Use this skill to write better, not to prove who wrote something.
