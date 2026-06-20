# Wikipedia-Catalogued Tells

Patterns from the largest public catalog of AI text: Wikipedia's editors flagging thousands of machine-written edits. These cover ground the other reference files miss. Sources at the bottom.

## Why AI sounds like AI

A model predicts the most probable next token. Rare, specific, surprising facts are improbable, so the model sands them off and reaches for the common, safe, positive phrasing instead. The result reads confident and says little. Every rule below is a symptom of that one habit. When you cut a pattern, replace it with the specific thing the model avoided, not with a different generic phrase.

## Puffery (Travel-Brochure Tone)

Promotional warmth applied to neutral facts. Delete the adjective or replace it with a number, a name, or a quote.

- "nestled in," "in the heart of"
- "rich cultural heritage," "stunning natural beauty," "breathtaking"
- "boasts," "vibrant," "renowned," "groundbreaking," "iconic"
- "a diverse array of," "featuring," "captivates visitors"

Test: would this sentence appear in a brochure selling the thing? Then it is puffery.

## Significance Inflation

Telling the reader something matters instead of showing why. The page calls these the single most common AI tell.

- "stands as a testament to"
- "serves as a reminder"
- "plays a vital / pivotal / crucial / key role"
- "marks a pivotal moment in the evolution of"
- "left an indelible mark," "enduring legacy," "deeply rooted"
- "reflects a broader," "underscores the importance of"

Replace with the concrete consequence: who did what, and what changed.

## The "-ing" Tail (Fake Analysis)

A trailing participle clause bolted on to fake depth. Cut the tail or turn it into its own claim with a subject.

- "..., highlighting its importance."
- "..., reflecting broader trends."
- "..., ensuring long-term success."
- "..., fostering a sense of community."

Before: "The law passed in 1990, underscoring the government's commitment to reform."
After: "The law passed in 1990. Three more followed by 1995."

## Copula Avoidance

The model swaps plain "is/are" for inflated verbs. Plain is fine. Use it.

- "serves as," "stands as," "represents," "marks"
- "boasts," "features," "offers," "maintains"

Before: "The building serves as the company's headquarters."
After: "The building is the company's headquarters."

## The "Challenges and Future" Formula

A canned closing arc: concede a difficulty, then end on vague optimism.

- "Despite these challenges, ..."
- section headings named "Challenges and Legacy" or "Future Outlook"
- "ongoing efforts aim to," "is poised to," "remains to be seen"

Cut the formula. End on a fact, not a forecast.

## Sycophancy and Leftover Machine Voice

Chat-model residue that survives a copy-paste. In published prose these are fatal tells. Remove on sight.

- "Great question!" / "You're absolutely right!"
- "Certainly! Here's..." / "I hope this helps!"
- "As an AI language model," "I cannot," "As a large language model"
- "As of my last update," "based on my training data"
- "In conclusion," "In summary," "Overall,"
- "It's important to note that," "It's worth mentioning that"

## Elegant Variation

Swapping in synonyms to avoid repeating a word, so one thing wears five names in a paragraph. Readers lose the thread. Repeat the plain noun instead.

Before: "The artists resisted the rules. These creators pushed back against state-imposed norms. The non-conformists rejected socialist realism."
After: "The artists broke three specific rules: no abstraction, no irony, no Western influence. They painted all three anyway."

## Formatting Tells

These betray AI in posts, READMEs, and docs even when the prose is clean.

- Em dashes on every other line. The tell is frequency, not the dash itself. See the guardrail in SKILL.md.
- Title Case In Every Heading (use sentence case).
- **Bolding** every key term as if highlighting a textbook.
- Emoji used as bullets (✅, 🔴, 🚀) or section markers.
- Curly quotes and apostrophes (" " ' ') where straight ones (" ') belong.
- Inline-header lists: every bullet is "**Term**: explanation."
- Rule of three in lists by default: three bullets, three adjectives, three examples, every time. Use the true count.

## Machine Residue and Leaked Artifacts

Copy-paste from a chat tool drags fragments that no human would type. In published text these are immediate, fatal tells. Search and remove every one.

- Citation-markup leaks: `citeturn0search0`, `contentReference[oaicite:0]`, `oai_citation`, `[attached_file:1]`, `grok_card`.
- AI-tool URL parameters on links: `utm_source=chatgpt.com`, `utm_source=copilot.com`, `utm_source=openai`, `utm_source=claude.ai`, `utm_source=perplexity.ai`, `referrer=grok.com`. Strip the tracking parameter from the URL.
- Unfilled placeholders: `[Your Name]`, `[INSERT SOURCE URL]`, `[Describe the section]`, `2025-XX-XX`, and stray HTML or Markdown comments holding placeholder text.
- Reasoning-chain artifacts that escaped into prose: "Let me think step by step," "Breaking this down," "First, let's consider," "To approach this systematically."

## Vocabulary Drifts by Model Generation

The blacklist dates fast. Wikipedia tracks the high-frequency set shifting across model releases ("delve" and "tapestry" peaked in 2024; "showcasing," "enhance," and "emphasizing" dominate later). Do not trust any fixed list to stay current. Trust the mechanism at the top of this file: when a word is doing emphasis instead of carrying information, cut it.

## What Is NOT a Reliable Tell

Wikipedia warns against false positives. Do not flag text as slop for these alone:

- A positive or enthusiastic tone (humans write that way too).
- Simple words or short sentences.
- Correct, restrained use of any single device below the overuse threshold.

Edit for the patterns above, not for the vibe of confidence.
