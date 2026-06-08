# Changelog

## v2.0.0 — 2026-06-08

**Workflow-ready rebuild.** Redesigned for non-interactive use in n8n, scripts, and batch jobs.

### Breaking changes
- **Modes removed.** v1 had three extraction modes (A: homepage only, B: multi-page, C: multi-page + user context). v2 always runs multi-page (the old Mode B). Extra URLs and context files are still supported as optional parameters.
- **Human review is no longer a pipeline stage.** v1 required interactive review at Stage 4 before producing output. v2 produces output non-interactively. Review is now a post-processing companion workflow (`human-review-companion.md`), not a gate.
- **Output filename changed.** `BRAND.md` → `DESIGN.md`, `brand.json` → `design.json`. The file follows the DESIGN.md spec with Webflow-specific extensions.

### Added
- **Input/output contract.** Clear parameter definitions and return value schema for workflow integration.
- **`design.json`** — Machine-readable JSON output alongside DESIGN.md for programmatic consumption.
- **`extraction_log.json`** — Runtime metadata: URLs attempted, errors, timing, per-stage durations.
- **Confidence scoring.** `extraction_confidence` (0.0–1.0) computed from field coverage, expression coverage, inconsistency count, OOD flag, and URL coverage. Enables workflow gating.
- **`failure-modes.md`** — Typed error catalog. Every failure has a code, behavior, and return value. Workflows can branch on status without parsing error messages.
- **`human-review-companion.md`** — The v1 review prompts, restructured as a post-extraction companion workflow for humans who want to refine output.
- **Structured gap reporting.** Gaps are reported in the output with field name, reason, and suggested resolution — no interactive resolution needed.
- **`next_action_suggested` field.** Return value tells the orchestrating workflow what to do next (ready_for_generation, needs_human_review, needs_re_extraction, site_blocked).

### Changed
- Pipeline collapsed from 5 stages to 4 (Discovery → Accuracy Extraction → Expression Analysis → Assembly).
- Inconsistency handling changed from "ask the user" to "record in output and continue."
- Out-of-distribution handling changed from "warn and wait for confirmation" to "flag, lower confidence, continue."

### Removed
- `review-prompts.md` — content moved to `human-review-companion.md`.
- Mode A (homepage only) and Mode C (multi-page + user context) as distinct modes. Multi-page is always on; extra URLs and context files are optional parameters.

---

## v1.0.0 — 2026-06-03

**Initial skill.** Interactive extraction pipeline with three modes and required human review.

### Features
- Five-stage pipeline: Discovery → Accuracy Extraction → Expression Analysis → Hybrid Review → Assembly
- Three extraction modes: A (homepage only), B (multi-page), C (multi-page + user context)
- Brand accuracy extraction: colors, typography, component shapes, density, assets
- Brand expression analysis: color application, typographic hierarchy, density rhythm, component shape consistency, asset treatment
- Required human-in-the-loop review at Stage 4 with structured prompts
- Inconsistency detection and reporting
- Out-of-distribution detection for non-B2B-SaaS sites
- DESIGN.md spec compatible output format
- B2B SaaS pattern tuning with reference brand anchors

### Known limitations
- Required interactive review made the skill unusable in workflow contexts (n8n, scripts)
- No machine-readable JSON output
- No structured failure modes — errors required human resolution
- No confidence scoring
- No extraction logging
