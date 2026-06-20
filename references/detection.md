# How Detection Works, and What Human Writing Does Instead

This file exists because the goal is not "follow a blacklist." The goal is to write prose that a reader, an editor, or an AI detector cannot distinguish from a person who knows the subject. To do that, understand what the detectors and the editors are actually measuring, then write the thing they measure in human prose.

## How machine detectors decide

Statistical detectors (GPTZero, Pangram, Originality, and the rest) lean on two measurements. Neither is magic; both follow from the root cause in SKILL.md.

- **Perplexity** is how surprised a language model is by the next word. A model writes low-perplexity text by definition: it picks the most probable word every time. Human experts pick the precise word, which is often improbable. A specific proper noun, a number, a piece of jargon used correctly, an unexpected verb, all raise perplexity. Vague safe phrasing lowers it. Every time you replace a generic phrase with the specific fact it was hiding, you raise perplexity toward the human range.
- **Burstiness** is how much sentence length and complexity vary across the passage. Humans write a nineteen-word sentence, then a four-word one, then a thirty-word one with two subordinate clauses. Models hold a steady fifteen-to-twenty-word cadence. Low burstiness is the single most mechanical signal in otherwise-clean prose.

These metrics are not reliable on their own, and the vendors admit it: formal academic prose and writing by non-native speakers also score low. So do not chase a perplexity number. Use the insight: specificity raises perplexity, varied rhythm raises burstiness, and both are things good human writers do anyway.

Human editors run a different check. They look for the tells catalogued across these reference files, and they look for the absence of the things below.

## What verified, widely-read human writing does

Read essays that reached a large audience and were unambiguously written by a person (Paul Graham's essays, long-form magazine reporting, a popular engineer's blog, a well-regarded Substack). They share habits an AI draft lacks. Add these in; do not just strip tells out.

- **Concrete, checkable specifics.** A name, a date, a number, a brand, a street, a quote. "We cut deploy time from 40 minutes to 90 seconds" beats "we dramatically improved our deployment pipeline." The specific is improbable, which reads human and scores high on perplexity. If you cannot supply a real specific, cut the sentence rather than reaching for a vague filler.
- **A point of view with a person behind it.** Human writers commit to a claim and own it. "I think X is wrong, and here is the time it cost me a week." AI hedges into neutral consensus. First person, when the piece allows it, with a real opinion, is hard to fake and easy to read.
- **Uneven rhythm.** A short sentence after a long one. A one-line paragraph when the point earns it, then a dense paragraph. Read your draft aloud; if every sentence breathes at the same length, break the pattern by hand.
- **Lived detail, not summary.** The smell of the server room, the exact error message, the thing the customer actually said. Models summarize because the specific instance is improbable. The instance is what readers remember.
- **Intellectual honesty.** Real writers admit what they do not know, change their mind mid-essay, concede the strong version of the opposing argument. AI defaults to confident closure. A genuine "I'm not sure why this works" is more convincing than a manufactured conclusion.
- **Earned transitions.** Human paragraphs connect by logic, not by "Moreover" and "Furthermore." Each paragraph should depend on the one before it. If you can shuffle the paragraphs and the piece still reads, the connective tissue is missing.
- **The right word repeated.** Humans repeat the plain noun. AI cycles synonyms to avoid repetition (see Elegant Variation in wikipedia-tells.md). Repeat "the engine" five times before you reach for "the powerplant."

## The comparison test

Put a paragraph of your draft next to a paragraph from a human-written piece in the same genre. Ask:

1. Which paragraph contains more checkable facts? If theirs does, you are under-specified.
2. Whose sentences vary more in length? If theirs do, your rhythm is too even.
3. Whose claims could only have been written by someone who was there? If theirs, you summarized instead of reported.
4. Could you swap any two of your sentences without harm? If yes, those sentences carry no load.

Fix the gap the comparison exposes. That is the work; the blacklists in the other files are only the floor.

## Sources

Detection-mechanism and tell research drawn from: Wikipedia's "Signs of AI writing" community catalog; GPTZero and Pangram Labs write-ups on perplexity and burstiness; QuillBot's burstiness/perplexity explainer; the open-source `avoid-ai-writing` skill (conorbronsdon); and published guides on spotting AI writing (oliviacal, vrid, makeuseof, Literary Hub). Human-writing habits drawn from analyses of Paul Graham's essays ("Writing, Briefly," "Good Writing") and long-form editorial practice.
