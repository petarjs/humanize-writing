---
name: humanize-writing
description: >-
  Use this when asked to humanize text, make writing sound like a real person,
  or get it past AI detectors, such as press answers, pitches, emails and posts
  written in the user's voice.
---

# Humanize writing (no detector needed)

These rules came from about 50 rounds of AI-detector testing. The main lesson: **polished explanatory prose gets flagged no matter how you rewrite it. The person's own words, and casual asides attached to them, pass.** So build the text from real human material, and don't try to disguise AI prose.

## Hard limits

- Invent no facts, numbers, quotes, events or people. Use only what the user gave you or what's in their own messages and files.
- No tricks: no invisible characters, homoglyphs, deliberate typos, or gibberish. The text has to stay readable and honest.
- Leave out anything the user said is off-limits (a word, a name, dates). Check this before delivering.

## Step 1: Gather real material first

1. Collect the facts the piece needs: who the person is, what happened, numbers they've stated.
2. Collect the person's **own words** on the topic: their chat messages, notes, emails, the instructions they gave to people or agents. Search past transcripts when available. Their real sentences are the strongest human signal there is.
3. Pick 3 to 6 quotes that are vivid and on topic, with their natural grammar, slang and punctuation left intact. Ask before using anything that could embarrass them in front of the audience.
4. Note their style: sentence length, casing, filler words ("ok so", "honestly", "ah man"), how they open and close, and whether they're a non-native speaker and which quirks show it.

## Step 2: Structure

- Keep any required structure (question headings, greeting, sign-off) exactly as given.
- Answer each question directly in the first line or two. Passing a detector is worthless if the answer misses the point.
- For "which X matters most"-type questions: give a one-line ranking with a hedge ("not 100% sure on the order"), then one short labeled part per item.
- Lead with what happened, not principles. Stories and real incidents pass. General explanations get flagged.

## Step 3: Write it in the person's voice

**Pattern that worked best:** label, then a short parenthetical with the context, then their real quote.

> Permissions (i approved every send, then got lazy and clicked yes without reading, now only risky stuff waits for me): "<their real quote>"

For text you have to write yourself:

- Keep it short. Long stretches of composed text get flagged, and they can even drag nearby quotes back to "AI".
- Put connective explanation inside parentheticals or asides next to a quote, not in standalone sentences.
- Mix lengths: one long rambling sentence, then a short one, then an aside.
- Sound like someone talking: "so about me first", "lets say", "i think people forget this", "I'd guess... but I never really counted".
- Hold opinions with some edge, and admit uncertainty.
- Lowercase sentence starts and loose grammar are fine when they match how the person writes. Don't overdo it in formal contexts.
- Concrete beats abstract: real counts, real tools, real mistakes.

## Patterns that get flagged (remove them all)

- "It's not X, it's Y", "The question isn't X. It's Y."
- Neat triplets and parallel lists everywhere ("what it can touch, what it remembers, who checks it" is fine once, never repeatedly).
- Classic LLM analogies spelled out in tidy mappings ("X is the laptop. Y is the handbook. Z is the manager."). If you need an analogy, squash it into one loose run-on sentence.
- Aphoristic closers and summary lines ("That's why...", "In short...", "The lesson:").
- Em dashes, bold labels, colon-heavy "Label: explanation" lines.
- Words like delve, crucial, landscape, leverage, robust, seamless, navigate, tapestry.
- Smooth transitions ("Moreover", "Additionally", "That said").
- Even, polished, well-balanced paragraphs.
- A heavy non-native style, all-lowercase or terse fragments **on their own** don't help. They only work around real quotes.

## Step 4: Self-check (in place of a detector)

Score every paragraph and rewrite any that fails 2 or more checks:

1. Does it contain the person's real words, or hang off a quote?
2. Is there an uneven rhythm, with at least one long and one short sentence?
3. Is there a concrete detail only this person would know?
4. Is there an aside, a hedge or a mild opinion?
5. Is it free of every flagged pattern above?
6. Would this person actually type this sentence to a friend?

Then, for the whole text:

- Composed explanatory text should be under about 40% of the body, and the rest should be quotes and story.
- Every question is answered on point.
- No banned words, no dates if excluded, no invented facts.
- Read it aloud. Anything that sounds like a brochure gets rewritten or cut.

## Step 5: Deliver

- Send the clean text first, then two short lines: what tradeoffs you made (casual tone, lowercase, compressed explanations) and anything the user should confirm (quotes they're OK making public, estimated numbers).
- If a detector is available, test the full text. Then rewrite only the flagged sentences using the Step 3 patterns, and retest. When asked for a threshold (e.g. 30% or less AI), stop as soon as you meet it rather than chasing 0% at the cost of clarity.
