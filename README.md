# Unslop

A skill for removing AI tells from prose.

## What this is

AI writing has patterns. Predictable phrases, structures, rhythms. This skill teaches Claude (or any LLM) to catch and remove them.

## Design notes

- **Root-cause framing.** The skill explains *why* models slop (they trade rare specific facts for common safe phrasing) so it generalizes past any fixed blacklist.
- **A guardrails section.** Over-applied, de-slop rules grind prose into choppy fragments, no connective tissue, every sentence the same length, which is its own AI tell. The guardrails preserve meaning, allow justified passive voice, keep load-bearing adverbs, and allow a single em dash.
- **Wikipedia-catalogued tells.** A reference file covering puffery, significance inflation, the "-ing" fake-analysis tail, copula avoidance, the "challenges and future" formula, sycophancy/leftover machine voice, and formatting tells, drawn from Wikipedia's ~15,000-word community catalog.
- **A hard gate.** Never fabricate a fact to replace a vague one; never drop a real claim. Verify before scoring.
- **Detection-aware.** A reference file explains what statistical detectors actually measure (perplexity and burstiness) and how verified, widely-read human writing reads, so the skill adds human signal instead of only stripping AI signal.

## Skill Structure

```
unslop/
├── SKILL.md                  # Core instructions + guardrails
├── references/
│   ├── phrases.md            # Phrases to remove (incl. ghost citations, conjunctive openers, hedging, social hooks)
│   ├── structures.md         # Structural patterns to avoid (incl. rule of three, false concession)
│   ├── wikipedia-tells.md    # Puffery, significance inflation, copula avoidance, machine-residue leaks
│   ├── detection.md          # How detectors work + what human writing does instead
│   └── examples.md           # Before/after transformations
├── README.md
└── LICENSE
```

## Quick start

**Claude Code:** Add this folder as a skill.

**Claude Projects:** Upload `SKILL.md` and reference files to project knowledge.

**Custom instructions:** Copy core rules from `SKILL.md`.

**API calls:** Include `SKILL.md` in your system prompt. Reference files load on demand.

## What it catches

**Banned phrases** - Throat-clearing openers, emphasis crutches, business jargon, all adverbs, vague declaratives, meta-commentary. See `references/phrases.md`.

**Structural clichés** - Binary contrasts, negative listings, dramatic fragmentation, rhetorical setups, false agency, narrator-from-a-distance voice, passive voice. See `references/structures.md`.

**Sentence-level rules** - No Wh- sentence starters, no em-dash overuse, no staccato fragmentation, no lazy extremes, active voice required.

**Citation and attribution** - No "studies show" or "experts agree" without a named source; no invented citations; no speculative gap-filling ("is believed to have"). See `references/phrases.md`.

**Machine residue** - Strips leaked citation markup, `utm_source=chatgpt.com` link parameters, and unfilled `[placeholders]`. See `references/wikipedia-tells.md`.

## Scoring

Rate 1-10 on each dimension:

| Dimension | Question |
|-----------|----------|
| Directness | Statements or announcements? |
| Rhythm | Varied or metronomic? |
| Trust | Respects reader intelligence? |
| Authenticity | Sounds human? |
| Density | Anything cuttable? |
| Specificity | Concrete facts or generic filler? |

Below 42/60: revise.

## License

MIT. Use freely, share widely.
