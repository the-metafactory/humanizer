---
name: humanizer
effort: low
version: 4.0.0
description: |
  Remove signs of AI-generated writing from German and English text. Use when
  editing or reviewing text to make it sound more natural and human-written.
  Holds the ideal result, hard limits, the tells of AI prose and word lists for
  both languages; the principal's corrections come from the taste folder in the
  Soma home.
allowed-tools:
  - Read
  - Write
  - Edit
  - Grep
  - Glob
  - AskUserQuestion
---

# Humanizer

## Ideal result

Text that reads as if its author wrote it for one reader. The meaning, the facts and the language are those of the original. Each thing is said once, plainly, and none of the tells below is left. Sentences that were already human are unchanged.

## The principal's taste

Before you edit, read `profile/taste/writing.md` in the Soma home (`SOMA_HOME`, by default `~/.soma`), and the corrections it names. Where they disagree with this skill, they win. Without them, this skill is enough.

## Hard limits

- Dashes: aim for none. At most 1 per 1,000 words in English; in German at most about 1 per 300, never two in one paragraph.
- At most one bold phrase per section, none in headings.
- At most one rule-of-three per piece.
- At most one "notably", "interestingly" or "importantly" ("bemerkenswert", "interessanterweise", "wichtig ist") per 2,000 words.
- No more than 3 headings per 300 words or 7 bullets per 200 words. Beyond that, prose.

## Guards

- Add no fact, name, number, source, opinion or feeling that the original does not have. Where a vague sentence needs a specific, ask for it or cut the sentence.
- Never translate. German keeps its own quotation marks («» in Switzerland) and its own dash (–).
- Quoted examples, code and illustrative text are exempt. A text about AI writing may quote the tells.
- Literal terms of art stand: test harness, attack surface, cryptographic primitive.
- Do not polish a human text into evenness. Odd word choices and uneven pacing stay.
- Deliver the edited text. A note on the changes is one or two lines, and only when it helps.

## Words

[WORDS.md](WORDS.md) lists English and German words to replace, words that are only a sign in clusters, and German sentence shapes. Read the part for the language of the text.

## Tells

Worst first. The first group destroys trust on sight.

**Credibility**
- Chat leftovers: "I hope this helps", "Certainly!", "Great question", "Let me think step by step", "Um Ihre Frage zu beantworten".
- Knowledge-cutoff disclaimers.
- Vague authorities: "experts argue", "industry reports".
- Inflated significance: "marks a pivotal moment", "is a testament to", "spielt eine zentrale Rolle".

**Obvious**
- "Not only X but Y", "It's not just X, it's Y", "nicht nur X, sondern auch Y".
- Stock openers: "In today's fast-paced world", "Let's dive in", "In der heutigen Welt", "Werfen wir einen Blick auf".
- Promotional adjectives, and participles tacked on for depth: "…, highlighting its importance".
- "Serves as", "boasts", "stellt dar", "verfügt über" for "is" and "has".
- One thing under three names within a paragraph.
- Bold used mechanically, bullets that open with a bold label and a colon, title case in headings, emoji, curly quotes in English.
- Prose that performs its own quality. The text explains its punchline ("Das ist der Kern"), ends a paragraph like a film trailer ("Erste Risse im Lagebild."), vouches twice for its realism, tells the reader what to notice ("Wichtig:"), closes on a maxim, or stacks rhetorical questions.
- Announced candour or emotion: "to be honest", "what surprised me most", "ehrlich gesagt".
- Invented novelty: "a concept nobody has named".

**Polish**
- Upbeat endings with nothing in them, and "challenges and outlook" sections.
- Triads, false ranges ("from hobbyists to enterprises"), stacked hedges, filler ("in order to", "at this point in time").
- Even rhythm: every sentence 15 to 25 words, every paragraph the same size, paragraphs that could be shuffled.

German gives itself away by sentence shape even when every word is clean: a contrast with a dramatic comma ("X, und keiner davon ist Y"), "ein X, nicht zehn", fronted predicates for emphasis, a question asked only to introduce its answer, noun chains. Say it in one full sentence, in normal word order. Longer and flatter beats short and clever.

## How strict

- Essays, blog posts, course and offer copy: everything applies.
- Technical documentation: clarity before voice. Lists are fine, and words such as "robust" can be technical.
- Reports for customers: sober. Headings and numbered questions are legitimate; opinions are rare.
- Short mail: only the first group and the worst of the second.
- Social posts: fragments, one question and lists are fine.

A few hits in a text that already varies call for changed phrases. When words, shapes and rhythm are all off, rebuild it from its core point; patching that much leaves a patchwork.

## Sources

- [Wikipedia: Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing), maintained by WikiProject AI Cleanup.
- [LifeOS AI Writing Patterns](https://docs.ourlifeos.ai/Writing__AIWritingPatterns): severity order, limits, strictness by kind of text.
- [pstack unslop](https://github.com/cursor/plugins/blob/c742dd61706fbacc1b95f1a20b7b988cf096ce6c/pstack/skills/unslop/SKILL.md) (MIT, © 2026 Lauren Tan): the metaphor nouns in WORDS.md.
- German tells and the self-congratulation group: editing feedback, July to December 2026.
