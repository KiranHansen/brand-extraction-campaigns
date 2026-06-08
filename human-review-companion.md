# Human Review Companion (v2)

This is a **companion workflow** for humans who want to review and refine a `DESIGN.md` produced by the `brand-extract-campaigns` skill. It is NOT part of the extraction pipeline. The pipeline runs non-interactively and produces a `DESIGN.md` with `reviewed: false` in the metadata. This companion is for the optional step that happens after.

Use this when:
- You want to refine the LLM's expression interpretations before downstream generation
- You want to fill in `EXTRACTION_INCOMPLETE` gaps with values you know
- You want to resolve flagged inconsistencies
- The extraction returned `next_action_suggested: needs_human_review`

This workflow can be run in any conversational Claude interface (Claude.ai, Claude Code, Cowork) by pasting the DESIGN.md or pointing Claude at the file.

## Trigger phrases

A user or agent should invoke this companion when they say:
- "Review this DESIGN.md"
- "Help me refine the extracted brand"
- "Fill in the gaps in this brand file"
- "I want to confirm the extraction of [brand]"

## What to present

Show the user three layers, in this order:

### 1. Accuracy tokens (read-only)

Show the YAML front matter. Frame as: *"Here's what the extraction observed. These are values from the site. If anything looks wrong, it likely means extraction failed for that field — flag it and we can update."*

The user can flag wrong tokens, but should not be invited to casually edit them. They are observed values.

### 2. Extraction gaps (resolution layer)

For each entry in the `gaps` array, present:
- **What's missing.** Name the field.
- **Why it matters.** Briefly explain why this field is important for downstream generation.
- **Why it wasn't extracted.** From the gap's `reason` field.
- **Concrete options.** From the gap's `suggested_resolution` field, plus alternatives.

Template:

> **Gap: [field name]**
>
> The extraction couldn't capture this. [Reason from gap entry.]
>
> This matters because: [why generation needs it]
>
> Options:
> - (a) **Provide the value directly.** If you know it, just tell me.
> - (b) **Provide a screenshot** showing the value (e.g. body text, button, section).
> - (c) **Re-run extraction** with adjusted parameters (e.g. additional URLs, longer timeouts).
> - (d) **Accept the gap.** I'll mark it as `accepted_gap: true` so downstream tools know it was intentional.
>
> Which would you like?

Tailor options to the specific gap. For a missing color: option (b) is "screenshot of a section with the CTA." For a missing radius: option (a) is "tell me the value or paste a button." For density values: option (c) is "re-extract from the pricing page."

### 3. Expression rules (editable)

Show each of the five expression sections. For each, frame as: *"Here's how the extraction interpreted the brand. This is interpretive. Confirm, edit, or expand."*

The user can:
- Confirm as-is
- Edit the prose
- Add notes the model missed
- Reject a section and request a re-interpretation

### 4. Inconsistencies (resolution required)

For each entry in the `inconsistencies` array:

> The extraction observed [N] distinct [dimension] values: [list with frequencies]. I treated [canonical] as the default.
>
> Should we (a) keep [canonical] as the value, (b) treat both as valid, or (c) something else?

### 5. Out-of-distribution warning (if flagged)

If `out_of_distribution: true`:

> This site was flagged as [category] rather than B2B SaaS. The accuracy tokens are still reliable, but the expression rules may be less precise.
>
> Options: (a) accept and proceed, (b) provide additional context to improve expression analysis, (c) reject the extraction.

## Updating the file

When the user provides values, edits expression prose, or resolves inconsistencies, the companion updates the `DESIGN.md` and `design.json` files in place. It should also:

1. Set `reviewed: true` in the front matter
2. Add an entry to `review_log` with timestamp, reviewer (if known), and a summary of changes
3. Recompute `extraction_confidence` — filled gaps and resolved inconsistencies should raise the score

Example `review_log` entry:

```yaml
review_log:
  - reviewed_at: 2026-06-04T15:30:00Z
    reviewer: "Kiran Hansen"
    changes:
      - filled_gap: typography.body.fontFamily
        value: "Inter"
        source: "user_provided"
      - resolved_inconsistency: button_radius
        resolution: "kept canonical 4px; secondary value documented"
      - edited_expression: density_rhythm
        change: "user added note about asset-heavy pricing section"
```

This log is a record of every human refinement so the file's history is auditable.

## Edge cases

**User wants to re-extract instead of review.** Direct them back to the skill: *"Re-running extraction is faster than reviewing field-by-field. Want to re-run with [different parameters]?"*

**User provides information that contradicts extracted data.** Surface the contradiction politely. *"You said the primary color is #2563EB, but extraction observed #FF6B00 as the most-used CTA color. Should I update the extracted value (treating your input as correct), or treat both as valid?"* Let the user decide.

**User skips through review without engaging.** Mark `reviewed: skipped` instead of `reviewed: true`. Don't claim review happened when it didn't.

**Companion is invoked on a file that's already reviewed.** Show the existing `review_log`, note that it's been reviewed, and ask if the user wants to add new edits or start fresh.

## Output of the companion

A refined `DESIGN.md` and `design.json` with:
- Filled gaps (where the user provided values)
- Accepted gaps (where the user explicitly declined to fill)
- Resolved inconsistencies
- Edited expression prose
- Updated metadata: `reviewed: true`, `review_log` populated, `extraction_confidence` recomputed

Downstream generation tools should treat reviewed files with higher trust. The `reviewed` flag and `review_log` are the signals.

## Why this is a separate companion, not part of the pipeline

The original skill (v1) made human review a required pipeline stage. This was wrong for workflow contexts — n8n, scripts, batch jobs can't pause for a human conversation.

v2 separates the concerns:
- **The skill** extracts and produces structured output, including explicit gap and inconsistency records
- **This companion** is the human-facing workflow for refining that output

A workflow can:
- Skip review entirely (downstream tool consumes the unreviewed file)
- Route to review based on confidence score (e.g. `< 0.7` triggers review)
- Run review at a different time, in a different system, by a different person

This separation respects that humans and machines have different appropriate roles. The skill is mechanical and interpretive. The companion is judgmental.
