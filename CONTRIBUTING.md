# Contributing

This skill is maintained by the Campaigns design + product team. Contributions welcome from anyone at Webflow working on brand extraction, generation quality, or related tooling.

## How to propose changes

1. **Open an issue first** for anything non-trivial. Describe what you want to change and why. This avoids wasted work if the change conflicts with something in flight.
2. **Branch from `main`.** Name your branch descriptively: `fix/color-extraction-dark-mode`, `add/motion-extraction`, `refine/expression-prompts`.
3. **Make your changes.** Edit the relevant `.md` files in `skill/` or `skill/references/`.
4. **Open a PR.** Include:
   - What changed and why
   - Which reference files were modified
   - If you changed the output schema: what downstream consumers need to update
5. **Tag a reviewer.** Kiran (design), Cari (PM), or the assigned engineer.

## What lives where

| Change type | Where to edit |
|---|---|
| Pipeline stages, I/O contract, core principles | `skill/SKILL.md` |
| How tokens are extracted (colors, fonts, shapes, density, assets) | `skill/references/accuracy-extraction.md` |
| How expression is interpreted (LLM prompts, grounding rules) | `skill/references/expression-analysis.md` |
| Output file schemas (DESIGN.md, design.json, extraction_log) | `skill/references/output-format.md` |
| Error handling and failure codes | `skill/references/failure-modes.md` |
| B2B SaaS heuristics and reference brands | `skill/references/b2b-saas-patterns.md` |
| Post-extraction human review workflow | `skill/references/human-review-companion.md` |
| Scoring rubric (how we evaluate output quality) | `docs/scoring-rubric.md` |

## Guidelines

- **Keep the skill non-interactive.** v2 is designed for workflow contexts. Don't add interactive prompts or required human-in-the-loop steps to the pipeline. If you want to add human review features, they go in `human-review-companion.md`.
- **Every failure needs a typed code.** If you introduce a new failure mode, add it to `failure-modes.md` with a code, trigger, and behavior. Workflows branch on these codes.
- **Test against real brands.** Before proposing changes to extraction logic, run the skill against at least 2-3 B2B SaaS sites and include the output (or a summary) in your PR.
- **Update the CHANGELOG.** Every PR should include a changelog entry under an `[Unreleased]` section.
- **Don't break the output schema without discussion.** The `design.json` schema is a contract that downstream consumers depend on. Schema changes need an issue first so consumers can prepare.

## Adding a new vertical (beyond B2B SaaS)

The skill is currently tuned for B2B SaaS. To add support for another vertical:

1. Create a new patterns file: `skill/references/<vertical>-patterns.md` (modeled after `b2b-saas-patterns.md`)
2. Update `skill/SKILL.md` to reference the new patterns file
3. Update the out-of-distribution detection logic to route to the correct patterns file based on site signals
4. Test against 5+ brands in the new vertical
5. Open a PR with the test results

## Questions?

Open an issue or reach out in `#tmp-wg-campaigns-page-generation`.
