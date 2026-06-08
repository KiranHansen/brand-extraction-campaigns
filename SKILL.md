---
name: brand-extract-campaigns
version: 2.0
description: Extract a B2B SaaS brand's visual identity from a URL and produce a structured DESIGN.md file (plus a parallel design.json) for downstream landing page generation. Captures both brand accuracy (the tokens the brand uses — colors, typography, component shapes, density, assets) and brand expression (the rules for how the brand applies those tokens). Designed to run non-interactively in workflow contexts (n8n, scripts, batch jobs). Use whenever someone wants to extract a brand from a website for use in AI-generated landing pages, marketing pages, or campaign assets. Also trigger on phrases like "build a brand brief," "extract design system," "create a DESIGN.md," "create a BRAND.md," "pull this brand into Webflow," or "analyze this site's brand." Tuned specifically for B2B SaaS brand patterns; flags non-SaaS sites as out-of-distribution rather than silently producing degraded output.
---

# Brand Extract: B2B SaaS (v2)

This skill extracts a B2B SaaS brand from a live website and produces a structured Markdown file (`DESIGN.md`) plus a parallel JSON file (`design.json`) that downstream landing page generation can consume.

**v2 is workflow-ready.** It runs non-interactively (no required human-in-the-loop step), has a clear input/output contract, defines structured failure modes, and produces parallel Markdown and JSON output. It is designed to be invoked from an n8n node, a script, a batch job, or an interactive session — the contract is the same regardless.

If a human wants to review or refine the output after extraction, they can — see `human-review-companion.md` for guidance. But review is post-processing, not part of the pipeline.

## What this skill captures

Two distinct layers:

- **Brand accuracy** — the literal values the brand uses (hex codes, font families, radius values, spacing units, asset URLs). Extracted mechanically from the rendered page.
- **Brand expression** — the rules for how the brand applies those values (color hierarchy, type pairing, density rhythm, asset treatment). Interpreted by analyzing the rendered site and accuracy data; requires LLM judgment.

The output uses the [DESIGN.md format](https://github.com/google-labs-code/design.md) for the accuracy tokens (YAML front matter) and adds a structured `## Expression` section in the Markdown body for the application rules.

## Input / output contract

**This is the contract n8n nodes and other workflow tools should build against.**

### Input

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `url` | string | yes | — | Brand homepage URL. Must include scheme. |
| `output_dir` | string | no | `./` | Directory to write output files and assets. Created if it doesn't exist. |
| `brand_slug` | string | no | inferred from URL | Used as a filename prefix and asset subfolder name. |
| `extra_urls` | string[] | no | [] | Additional URLs to include in extraction beyond auto-discovered canonical pages. |
| `context_files` | string[] | no | [] | Local file paths to additional context (brand book PDFs, voice guides, screenshots). |

### Output

The skill produces these artifacts at `<output_dir>/<brand_slug>/`:

| Artifact | Description |
|---|---|
| `DESIGN.md` | Human-readable Markdown file with YAML front matter (spec-compatible). |
| `design.json` | Machine-readable JSON containing the same data as the Markdown front matter, plus expression content. |
| `assets/` | Downloaded brand assets, organized by type. |
| `extraction_log.json` | Run metadata: URLs attempted, blocked, errors, timing, confidence. |

### Return value (stdout / API response)

On completion, the skill returns a JSON summary object:

```json
{
  "status": "success" | "partial" | "failed",
  "extraction_confidence": 0.0,
  "output_paths": {
    "design_md": "<path>",
    "design_json": "<path>",
    "assets_dir": "<path>",
    "extraction_log": "<path>"
  },
  "summary": {
    "urls_extracted": 0,
    "urls_blocked": 0,
    "assets_downloaded": 0,
    "gaps_count": 0,
    "inconsistencies_count": 0,
    "out_of_distribution": false
  },
  "next_action_suggested": "ready_for_generation" | "needs_human_review" | "needs_re_extraction" | "site_blocked"
}
```

This summary object is what an orchestrating workflow reads to decide what to do next. It can branch on `status` (success / partial / failed) and `next_action_suggested`.

## Core principles

These govern every stage of the pipeline:

**1. Explicit over silent.** When the skill encounters something uncertain, inconsistent, or unextractable, report it in the output. Never silently pick a value or fall back to a generic default. Downstream consumers should never wonder why output is missing or wrong.

**2. Non-interactive by default.** The skill completes without prompting the user. If something fails, it fails structurally — with a clear status and a populated `extraction_log.json` — not by asking a question that has no one to answer it.

**3. Accuracy is mechanical; expression is interpretive.** Treat them as distinct extraction problems with distinct tools. Accuracy uses deterministic CSS introspection (no LLM call required). Expression uses LLM judgment over rendered pages plus the extracted accuracy data as context (one LLM call).

**4. B2B SaaS tuned, not B2B SaaS only.** Heuristics, classification rules, and expression prompts are tuned for B2B SaaS patterns. When a site doesn't match those patterns, flag it as out-of-distribution and lower the confidence score; do not silently produce degraded output.

**5. Composable failure modes.** Every failure has a typed status. Workflows can branch on status without parsing error messages.

## Pipeline: four stages

v2 collapses the previous five stages into four by removing the required human review step. Review is now a post-processing option, not a pipeline stage.

### Stage 1: Discovery

Determine which pages to extract from. The skill always runs multi-page (the previous "Mode B"):

- The provided `url` (homepage)
- Auto-discovered canonical pages: `/pricing`, `/product`, `/about`, `/customers` (or `/clients`), `/features`
- Any URLs in `extra_urls`

Try common URL patterns first; if not present, parse the homepage navigation for likely matches. Limit to 6 pages maximum (homepage + 5 canonical/extra) to keep extraction time bounded.

**Required:** Use a headless browser (Playwright or Puppeteer) — most B2B SaaS sites render navigation client-side.

**robots.txt compliance:** If `robots.txt` disallows scraping of any URL, skip it and record the omission in `extraction_log.json`. Do not bypass robots.txt.

### Stage 2: Accuracy extraction

For each page in the set, load with a headless browser (post-JavaScript render) and extract the accuracy data per `references/accuracy-extraction.md`. This stage is **mechanical and does not require an LLM**.

Five token families:
1. **Colors** — computed values, frequency-ranked, semantic role assignment
2. **Typography** — computed values + authored CSS for fluid type detection
3. **Component shapes** — radius, border, shadow values across buttons, cards, fields, containers
4. **Density** — section padding, component padding, grid widths, content-to-whitespace ratios
5. **Assets** — logos, photography, illustration, icons; classified and downloaded locally

Output: structured JSON blob per page, plus downloaded assets. No prose yet.

See `references/accuracy-extraction.md` for detailed extraction logic per family.

### Stage 3: Expression analysis

Take the accuracy data from Stage 2 plus full-page screenshots of each extracted page. Pass both to an LLM with the expression analysis prompts in `references/expression-analysis.md`.

The model answers structured questions matched to the expression dimensions:
1. **Color application** — hierarchy, CTA convention, accent restraint
2. **Typographic hierarchy** — type pairing, scale ratio, weight distribution
3. **Density rhythm** — airy or compressed, section-to-section variation
4. **Component shape consistency** — radius consistency, container treatment, button hierarchy
5. **Asset treatment** — presence, placement, style, density

Output: structured Markdown prose, one section per expression dimension. Each section is grounded in evidence from the accuracy data.

**This is the only stage that requires an LLM call.** If LLM access fails, the skill writes the DESIGN.md with accuracy tokens only and marks `expression_extraction: failed` in the log. The output is partial but still usable.

### Stage 4: Assembly

Compose the final files per the template in `references/output-format.md`:

- `DESIGN.md` — YAML front matter (accuracy tokens) + Markdown body (expression prose + metadata)
- `design.json` — Same data in JSON form for machine consumption
- `extraction_log.json` — Run metadata
- `assets/` — Organized asset folder

Compute and write the `extraction_confidence` score (0.0–1.0) based on:
- Percentage of accuracy fields filled vs. gapped
- Percentage of expression fields populated
- Number of inconsistencies flagged
- Out-of-distribution flag

Return the summary JSON object described in the output contract.

## Handling difficult cases

These come up routinely. The skill must handle each explicitly via structured output, not interactive resolution.

### Inconsistent brands

When multiple values are observed for what should be a single design decision (two button radii, three header fonts):

1. Record all observed values with frequency counts.
2. Identify a *canonical* value if one is clearly more common.
3. Add an entry to the `inconsistencies` block in the front matter and in the JSON.
4. Continue extraction. The downstream consumer (or post-extraction human review) decides what to do.

Never silently pick one. Inconsistency is itself a finding.

### Sites that block scraping

Three failure modes, each handled by writing a structured status — not by stopping to ask:

| Situation | Behavior |
|---|---|
| `robots.txt` disallows | Skip the URL. Log it. Continue with other URLs. |
| Headless browser blocked by bot detection (Cloudflare challenge, etc.) | Stop extraction for that URL. Log it with `block_type: bot_detection`. If the homepage itself is blocked, return `status: failed`, `next_action_suggested: site_blocked`. |
| Network error or site down | Retry once with exponential backoff. If still failing, log and continue (or fail if homepage). |

Return value's `next_action_suggested` field tells the orchestrator what to do:
- `site_blocked` — workflow should escalate to a human or try alternative input (manual screenshots)
- `needs_re_extraction` — partial result; workflow could retry with different parameters
- `ready_for_generation` — clean enough to use

### Out-of-distribution sites

Detect in Stage 2 using signals from `references/b2b-saas-patterns.md`. If detected:

1. Mark `out_of_distribution: true` in metadata with detected category.
2. Lower the `extraction_confidence` score.
3. Continue extraction (don't stop). Out-of-distribution sites can still produce useful DESIGN.md files; the confidence score signals that the output may be lower quality.
4. Set `next_action_suggested: needs_human_review`.

### Extraction gaps

Fields that couldn't be extracted are marked `EXTRACTION_INCOMPLETE` in the DESIGN.md and listed in the `gaps` array of `design.json` and `extraction_log.json`. Each gap entry includes:

```json
{
  "field": "typography.body.fontFamily",
  "reason": "no computed style available for body text",
  "suggested_resolution": "provide a screenshot of body text or pass a brand book file"
}
```

This structured gap reporting is what enables downstream tools (or a follow-up human-review step) to handle gaps systematically. The skill does NOT engage in interactive gap resolution.

## Confidence scoring

The `extraction_confidence` score (0.0–1.0) is a single number summarizing how complete and reliable the extraction was. Computed as a weighted average:

| Factor | Weight | How computed |
|---|---|---|
| Accuracy field coverage | 0.4 | Fraction of expected accuracy tokens that were filled |
| Expression coverage | 0.3 | Fraction of expression dimensions with non-trivial content |
| Inconsistency penalty | -0.1 per | Each flagged inconsistency reduces confidence |
| OOD penalty | -0.2 | If `out_of_distribution: true` |
| URL coverage | 0.3 | Fraction of attempted URLs that succeeded |

Workflows can branch on the score:
- `> 0.85` → likely ready for generation
- `0.5 – 0.85` → usable but worth human review
- `< 0.5` → escalate; extraction was significantly degraded

## What's deliberately not in this skill

- **Motion and interactivity extraction.** Out of scope for v2.
- **Tonal register / voice analysis.** Visual identity only.
- **Multi-brand merging.** One brand per run.
- **Editing existing DESIGN.md files.** The skill creates, does not modify.
- **Interactive review.** Moved to `human-review-companion.md` — a separate workflow for humans who want to refine extracted brands.

## Reference files

- `references/accuracy-extraction.md` — Stage 2 extraction logic per token family
- `references/expression-analysis.md` — Stage 3 LLM prompts and grounding
- `references/output-format.md` — Output template (DESIGN.md, design.json, extraction_log.json schemas)
- `references/b2b-saas-patterns.md` — Patterns the skill is tuned for; used by Stage 2 heuristics and Stage 3 prompts
- `references/failure-modes.md` — Structured failure handling — every error has a typed status
- `references/human-review-companion.md` — Post-extraction human review workflow (optional, not part of the pipeline)
