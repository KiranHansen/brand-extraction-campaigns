# Brand Extract: Campaigns

Extract a brand's visual identity from a live website and produce a structured `DESIGN.md` for downstream landing page generation. Built for the Campaigns team at Webflow.

## What this does

Given a URL, the skill:

1. **Discovers** the homepage and canonical pages (pricing, product, about, customers)
2. **Extracts accuracy tokens** — colors, typography, component shapes, density, assets — mechanically from the rendered page using a headless browser
3. **Interprets expression rules** — how the brand applies those tokens (color hierarchy, type pairing, density rhythm, asset treatment) — using an LLM
4. **Produces** a `DESIGN.md` file (human-readable), a `design.json` file (machine-readable), downloaded assets, and an extraction log

The output is [DESIGN.md spec](https://github.com/google-labs-code/design.md) compatible in the front matter, with Webflow-specific extensions (expression analysis, gap tracking, confidence scoring) in the body.

## Why two layers

Most brand extraction tools stop at tokens: hex codes, font names, spacing values. This skill goes further by capturing **brand expression** — the rules for *how* the brand uses those tokens. A page can have the right colors and still feel nothing like the brand. Expression rules are what close that gap.

| Layer | What it captures | How it's extracted |
|---|---|---|
| **Brand accuracy** | Colors, fonts, radii, spacing, assets | Mechanically from rendered CSS (no LLM) |
| **Brand expression** | Color hierarchy, type pairing, density rhythm, shape consistency, asset treatment | LLM interpretation of accuracy data + screenshots |

## Who this is for

- **Engineers** building brand extraction into the Campaigns pipeline — use `skill/references/accuracy-extraction.md` and `skill/references/output-format.md` as implementation specs
- **Designers** evaluating brand extraction quality — use the accuracy/expression framework to diagnose where extraction is falling short
- **PMs** scoping brand extraction — the skill documents what's in scope, what's out, and how failures are handled
- **n8n / workflow builders** — the skill defines a clear input/output contract with typed failure modes (see `skill/references/failure-modes.md`)

## Repo structure

```
brand-extract-campaigns/
├── README.md                      ← you are here
├── CHANGELOG.md                   ← version history
├── CONTRIBUTING.md                ← how to propose changes
├── .gitignore
├── skill/                         ← the skill itself
│   ├── SKILL.md                   ← entry point, pipeline overview, I/O contract
│   └── references/
│       ├── accuracy-extraction.md ← Stage 2 spec: per-token extraction logic
│       ├── expression-analysis.md ← Stage 3 spec: LLM prompts for expression
│       ├── output-format.md       ← Output schemas (DESIGN.md, design.json, extraction_log.json)
│       ├── failure-modes.md       ← Typed error catalog for workflow branching
│       ├── b2b-saas-patterns.md   ← Heuristics and reference brands
│       └── human-review-companion.md ← Optional post-extraction review workflow
└── docs/                          ← supplementary documentation
    └── scoring-rubric.md          ← Brand accuracy + expression scoring rubric
```

## Quick start

### Install as a Claude Code skill (for testing)

```bash
# Clone to your Claude skills directory
git clone <repo-url> ~/.claude/skills/brand-extract-campaigns

# Or symlink if you want the repo elsewhere
git clone <repo-url> ~/repos/brand-extract-campaigns
ln -s ~/repos/brand-extract-campaigns/skill ~/.claude/skills/brand-extract-campaigns
```

### Run an extraction

In Claude Code, from a directory with Playwright installed:

```
Use the brand-extract-campaigns skill to extract the brand from https://linear.app
Save the output to ./linear/
```

### Use in an n8n workflow

The skill defines a clear input/output contract in `skill/SKILL.md` under "Input / output contract." The key fields:

**Input:** `url` (required), `output_dir`, `brand_slug`, `extra_urls`, `context_files`

**Output:** A JSON summary with `status` (success/partial/failed), `extraction_confidence` (0.0–1.0), `output_paths`, and `next_action_suggested` (ready_for_generation / needs_human_review / needs_re_extraction / site_blocked)

Branch your workflow on `status` and `next_action_suggested`.

## Current scope and limitations

**Tuned for B2B SaaS.** The heuristics, classification rules, and expression prompts are optimized for B2B SaaS brand patterns. Non-SaaS sites are flagged as out-of-distribution and produce lower-confidence output. We plan to expand to other verticals.

**Not yet extracted:** Motion/interactivity, voice and tone (copy), multi-brand merging.

**Requires a headless browser.** Playwright or Puppeteer — static HTML fetching is insufficient because most B2B SaaS sites render client-side.

## Status

In development. Currently being tested against a set of 10 B2B SaaS brands (see `skill/SKILL.md`). Looking for a first engineering implementation.

## Related work

- [Scoring rubric](docs/scoring-rubric.md) — the brand accuracy + expression rubric this skill is designed to score well against
- [DESIGN.md spec](https://github.com/google-labs-code/design.md) — the upstream format standard
- Campaigns Improved Generation doc (internal) — the generation pipeline this skill feeds into
