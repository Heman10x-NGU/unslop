---
name: unslop
description: Remove AI writing patterns from prose. Use when drafting, editing, or reviewing text to eliminate predictable AI tells.
metadata:
  trigger: Writing prose, editing drafts, reviewing content for AI patterns
  author: Heman10x-NGU
---

# Unslop

Eliminate predictable AI writing patterns from prose.

**The root cause:** a model reaches for the most probable phrasing, so it trades rare specific facts for common safe ones. Every rule below removes a symptom. Each time you cut a pattern, replace it with the specific thing the model avoided, not with another generic phrase. If you cannot name a specific replacement, the sentence had no content and should go.

## Core Rules

1. **Cut filler phrases.** Remove throat-clearing openers, emphasis crutches, and all adverbs. See [references/phrases.md](references/phrases.md).

2. **Break formulaic structures.** Avoid binary contrasts, negative listings, dramatic fragmentation, rhetorical setups, false agency. See [references/structures.md](references/structures.md).

3. **Use active voice.** Every sentence needs a human subject doing something. No passive constructions. No inanimate objects performing human actions ("the complaint becomes a fix").

4. **Be specific.** No vague declaratives ("The reasons are structural"). Name the specific thing. No lazy extremes ("every," "always," "never") doing vague work.

5. **Put the reader in the room.** No narrator-from-a-distance voice. "You" beats "People." Specifics beat abstractions.

6. **Vary rhythm.** Mix sentence lengths. Don't pad lists to three. End paragraphs differently. Don't lean on em dashes; one in a paragraph is fine, one every other line is the tell.

7. **Trust readers.** State facts directly. Skip softening, justification, hand-holding.

8. **Cut quotables.** If it sounds like a pull-quote, rewrite it.

9. **Drop the puffery and the praise of significance.** No travel-brochure adjectives ("nestled," "vibrant," "rich heritage"). No telling the reader something matters ("stands as a testament," "plays a vital role"). No chat-model residue ("Great question," "In conclusion," "As an AI"). Strip leaked artifacts (citation markup, `utm_source=chatgpt.com` links, unfilled `[placeholders]`). See [references/wikipedia-tells.md](references/wikipedia-tells.md).

10. **Attribute or cut.** No "studies show," "experts agree," or "research suggests" without naming the study, the expert, or the date. Name the source or state the claim on your own authority. Never invent a citation to fill the gap. See [references/phrases.md](references/phrases.md).

11. **Connect by logic, not by transition words.** Cut "Moreover," "Furthermore," "Additionally," "Notably." If two paragraphs need a conjunction to attach, they are not attached: rewrite or merge them. Don't default to the rule of three; use the true count.

12. **Add what the model left out, not just remove tells.** Stripping patterns gets you to neutral; it doesn't get you to human. Put in the concrete specifics, the point of view, and the uneven rhythm that verified human writing has. See [references/detection.md](references/detection.md) for how detectors measure this and how widely-read human prose reads.

## Guardrails (Read Before Cutting)

These rules sharpen prose. Over-applied, they grind it into a new monotone: choppy two-word fragments, no connective tissue, everything the same length. That is its own tell. Keep the cure from becoming the disease.

- **Preserve meaning and facts.** Never invent a claim, statistic, name, or date to replace a vague one. If the specific fact is not in the source, cut the sentence; do not fabricate it. Keep every real claim the author made.
- **Passive voice is allowed when the actor is unknown or irrelevant.** "The bridge was built in 1890" is correct. Force an actor only when hiding one drains the sentence.
- **Keep adverbs that change meaning.** "She spoke softly" is not the same as "She spoke." Cut empty intensifiers, keep load-bearing ones.
- **An em dash is fine once.** The tell is frequency, not existence. One em dash in a paragraph is punctuation; one every other line is the pattern. Prefer a comma or period; do not contort a sentence to avoid a single justified dash.
- **Three is allowed when three is the true count.** Cut padding to three, not real triples.
- **Vary the rhythm you create.** After cutting, reread. If you produced four short declaratives in a row, join two. Short-everything is as detectable as long-everything.

## Quick Checks

Before delivering prose:

- Any adverbs? Kill them.
- Any passive voice? Find the actor, make them the subject.
- Inanimate thing doing a human verb ("the decision emerges")? Name the person.
- Sentence starts with a Wh- word? Restructure it.
- Any "here's what/this/that" throat-clearing? Cut to the point.
- Any "not X, it's Y" contrasts? State Y directly.
- Three consecutive sentences match length? Break one.
- Paragraph ends with punchy one-liner? Vary it.
- Em dashes more than once a paragraph? Thin them to commas or periods.
- Vague declarative ("The implications are significant")? Name the specific implication.
- Narrator-from-a-distance ("Nobody designed this")? Put the reader in the scene.
- Meta-joiners ("The rest of this essay...")? Delete. Let the essay move.
- Puffery adjective ("vibrant," "nestled," "renowned")? Cut or replace with a fact.
- Sentence tells the reader it matters ("stands as a testament," "plays a vital role")? Show the consequence instead.
- Inflated copula ("serves as," "represents") where "is" works? Use "is."
- Trailing "-ing" clause faking analysis ("..., highlighting its importance")? Cut the tail.
- Chat residue ("Great question," "In conclusion," "I hope this helps")? Delete.
- Conjunctive opener ("Moreover," "Furthermore," "Notably")? Cut it; connect by logic or merge.
- Vague attribution ("studies show," "experts agree")? Name the source or state it yourself. Never invent one.
- Triple where the true count is one or two ("fast, reliable, and scalable")? Use the real count.
- Rhetorical question bridging a section ("So why does this matter?")? State the next claim instead.
- Self-labeling ("this is the interesting part")? Cut the label; let the point stand.
- Stacked hedges ("could potentially eventually")? State the claim or the uncertainty once.
- Leaked artifact (`citeturn`, `oai_citation`, `utm_source=chatgpt.com`, `[Your Name]`)? Strip it.
- Engagement hook or social closer ("here's the kicker," "must-read")? Delete.
- Enough concrete specifics (a name, number, date, quote) that only someone who knew the subject could have written it? If not, add them or cut the empty sentence.

## Scoring

Two gates. The first is pass/fail; the second is a judgment.

**Hard gate (must pass):** zero fabricated facts, zero dropped claims, zero leftover chat residue. Fail any and revise before scoring.

Then rate 1-10 on each dimension. Anchor each score: 3 means the pattern runs through most sentences, 7 means it survives in one or two places, 10 means it is gone without flattening the prose.

| Dimension | Question | A 3 looks like | A 9 looks like |
|-----------|----------|----------------|----------------|
| Directness | Statements or announcements? | Throat-clearing before most points | Claims land first word |
| Rhythm | Varied or metronomic? | Every sentence same length | Long and short mixed on purpose |
| Trust | Respects reader intelligence? | Explains the obvious, softens everything | States facts, lets reader judge |
| Authenticity | Sounds human or de-slopped-by-robot? | Choppy fragments, no connective tissue | Reads like one person talking |
| Density | Anything cuttable? | Padding survives | Every word load-bearing |
| Specificity | Concrete or generic? | Vague nouns, no names/numbers/dates | Checkable facts only an insider would know |

Below 42/60: revise. A high Directness score paired with a low Authenticity score means you over-cut into staccato; add the connective tissue back. A low Specificity score is the one detectors catch first: generic prose scores low on perplexity. Replace the vague nouns with real facts, or cut the sentences that have none.

## Examples

See [references/examples.md](references/examples.md) for before/after transformations.

## License

MIT
