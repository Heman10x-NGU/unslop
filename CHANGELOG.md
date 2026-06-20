# Changelog

## 2026-06-20

Researched current AI-detection methods (blogs, Reddit, Wikipedia's "Signs of AI writing," GPTZero/Pangram on perplexity and burstiness, the open-source `avoid-ai-writing` skill) and the habits of verified, widely-read human writing, then closed the gaps.

- New rules in `SKILL.md`: attribute or cut (no ghost citations), connect by logic instead of conjunctive openers, don't default to the rule of three, and add human signal rather than only stripping AI signal.
- New `references/detection.md`: how statistical detectors measure perplexity and burstiness, what verified human writing does (concrete specifics, point of view, uneven rhythm, intellectual honesty), and a side-by-side comparison test.
- `phrases.md`: added conjunctive openers, vague attribution / ghost citations, speculative gap-filling, prediction-hedging stacks, "Let's" filler, engagement hooks, social closers, and self-labeling significance.
- `structures.md`: added the rule of three, rhetorical-question section transitions, and false concession.
- `wikipedia-tells.md`: added machine-residue leaks (citation markup, `utm_source=chatgpt.com` links, unfilled placeholders, reasoning-chain artifacts).
- Scoring: added a Specificity dimension (now six dimensions, revise below 42/60). New before/after examples for ghost citations, the rule of three, and false concession.

## 2026-06-15

- Initial release.
- Core rules: cut filler, break formulaic structures, active voice, specificity, vary rhythm, trust the reader, drop puffery.
- Guardrails so de-slopping does not over-correct into staccato: preserve facts, allow justified passive voice, keep load-bearing adverbs, allow a single em dash.
- `references/phrases.md`, `references/structures.md`, `references/wikipedia-tells.md`, `references/examples.md`.
- Hard gate: no fabricated facts, no dropped claims. Anchored scoring rubric.
