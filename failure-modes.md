# Failure Modes (v2)

Every failure has a typed status. Workflows can branch on status without parsing error messages. This file enumerates the failure modes the skill must handle and what each one returns.

## Principle: structured failure, not interactive failure

v2 runs in non-interactive contexts (n8n, scripts, batch jobs). When something goes wrong, the skill cannot stop and ask the user a question. It must:

1. Log the failure to `extraction_log.json` with a typed error code
2. Continue if possible (partial extraction)
3. Stop and return a clear `failed` status if not possible
4. Always return a JSON summary describing what happened

This is the inverse of v1, which used "ask the user" as the default recovery mechanism.

## Failure mode catalog

### Discovery stage failures

| Code | Trigger | Behavior |
|---|---|---|
| `homepage_unreachable` | The provided URL returns a network error, 4xx, or 5xx | Stop. Return `status: failed`, `next_action_suggested: site_blocked`. |
| `homepage_blocked_by_robots` | `robots.txt` disallows the homepage URL | Stop. Return `status: failed`, `next_action_suggested: site_blocked`. Log includes the disallow rule. |
| `homepage_blocked_by_bot_detection` | Cloudflare challenge, CAPTCHA, or similar on the homepage | Stop. Return `status: failed`, `next_action_suggested: site_blocked`. |
| `homepage_blank_or_javascript_only` | Homepage loads but the rendered DOM is empty or has no extractable content | Stop. Return `status: failed`, `next_action_suggested: needs_re_extraction`. The site likely uses a rendering pattern Playwright can't handle without configuration. |

### Multi-page extraction failures

These do NOT stop the pipeline. They reduce confidence.

| Code | Trigger | Behavior |
|---|---|---|
| `canonical_page_not_found` | A canonical URL (e.g. `/pricing`) returns 404 | Skip. Log. Continue with other URLs. |
| `canonical_page_blocked_by_robots` | `robots.txt` disallows a canonical URL | Skip. Log. Continue. |
| `canonical_page_blocked_by_bot_detection` | A canonical URL hits bot detection | Skip. Log. Continue. The homepage extraction stands. |
| `extra_url_unreachable` | A user-provided `extra_url` fails | Skip. Log. Continue. |
| `nav_parse_failed` | Could not parse homepage navigation to discover additional pages | Continue with only the homepage. Lower URL coverage score. Log. |

### Asset extraction failures

These do NOT stop the pipeline.

| Code | Trigger | Behavior |
|---|---|---|
| `asset_download_failed` | An individual asset URL returned an error during download | Skip that asset. Log. Continue. Other assets and DESIGN.md still produced. |
| `asset_classification_uncertain` | An asset doesn't clearly fit any classification heuristic | Save the asset under `unknown/`. Note in `inconsistencies`. |
| `no_assets_found` | Page has no images, videos, or SVG content at all | Note in extraction_log. Don't fail. Some text-heavy brands legitimately have minimal assets. |

### Accuracy extraction failures

| Code | Trigger | Behavior |
|---|---|---|
| `playwright_unavailable` | Headless browser library is not installed or fails to launch | Stop. Return `status: failed`. This is an environment error, not a site error. Log with clear remediation. |
| `computed_styles_unavailable` | Could not extract computed styles from page (rare; e.g. iframe-only content) | Mark relevant fields as `EXTRACTION_INCOMPLETE`. Log. Continue with whatever was extractable. |
| `font_resolution_failed` | Could not determine which font from a font-stack actually loaded | Save the entire font-family stack as observed. Mark resolved font as `EXTRACTION_INCOMPLETE`. Continue. |

### Expression analysis failures

This is the only stage requiring an LLM. Failures here are recoverable.

| Code | Trigger | Behavior |
|---|---|---|
| `llm_api_unreachable` | LLM API returned a network error | Retry once with backoff. If still failing: write `DESIGN.md` with accuracy tokens only, mark `expression_extraction: failed` in log, return `status: partial`, `next_action_suggested: needs_re_extraction`. |
| `llm_rate_limited` | LLM API rate limit hit | Retry with backoff up to 2 minutes total. If still failing: same as `llm_api_unreachable`. |
| `llm_response_malformed` | LLM returned content that couldn't be parsed into the expected structure | Retry once. If still failing: use a fallback prompt that requests simpler output. If still failing: mark expression as failed and continue. |
| `screenshots_unavailable` | Could not capture page screenshots (Playwright screenshot failed) | Run expression analysis with accuracy data only (no visual context). Log degraded mode. Confidence is lower but extraction continues. |

### Assembly failures

| Code | Trigger | Behavior |
|---|---|---|
| `output_dir_unwritable` | The provided `output_dir` cannot be written to | Stop. Return `status: failed`. Environment error. |
| `output_dir_full` | Disk space exhausted during asset download | Stop. Return `status: failed`. |
| `json_serialization_failed` | Could not serialize the extracted data to JSON | Stop. Return `status: failed`. This indicates a bug in the skill itself. Log full state for debugging. |

## How errors appear in extraction_log.json

Every error becomes an entry in the `errors` array:

```json
{
  "errors": [
    {
      "code": "canonical_page_not_found",
      "url": "https://example.com/pricing",
      "stage": "discovery",
      "timestamp": "2026-06-04T12:00:15Z",
      "details": "HTTP 404 returned",
      "fatal": false
    },
    {
      "code": "asset_download_failed",
      "url": "https://cdn.example.com/hero.jpg",
      "stage": "accuracy_extraction",
      "timestamp": "2026-06-04T12:00:48Z",
      "details": "Connection timeout after 10s",
      "fatal": false
    }
  ]
}
```

`fatal: true` means the pipeline stopped because of this error. `fatal: false` means the pipeline continued. The overall `status` in the return value reflects whether any fatal errors occurred.

## Retry policy

The skill should NOT retry aggressively. Retries are explicitly limited:

- Network requests: 1 retry with exponential backoff (1s, 2s)
- LLM API calls: 1 retry on transient errors, up to 2 minutes total for rate limits
- Asset downloads: no retry — just skip if failed

Aggressive retry policies are an anti-pattern in workflow contexts. They turn fast failures into slow failures and waste compute. Workflows should retry the whole skill if needed, with adjusted parameters.

## Mapping failures to return value

| Severity | Examples | `status` | `next_action_suggested` |
|---|---|---|---|
| Total failure | Homepage blocked, Playwright unavailable, output dir unwritable | `failed` | `site_blocked` or environment-specific |
| Significant partial | Expression analysis failed, multiple canonical pages blocked, extraction_confidence < 0.5 | `partial` | `needs_re_extraction` or `needs_human_review` |
| Minor partial | One canonical page 404, some asset downloads failed, OOD flagged | `partial` | `needs_human_review` |
| Clean | No errors, confidence > 0.85 | `success` | `ready_for_generation` |

## Examples

### Example 1: Site fully blocks scraping

```json
{
  "status": "failed",
  "extraction_confidence": 0.0,
  "output_paths": {},
  "summary": {
    "urls_extracted": 0,
    "urls_blocked": 1,
    "assets_downloaded": 0,
    "gaps_count": 0,
    "inconsistencies_count": 0,
    "out_of_distribution": false
  },
  "next_action_suggested": "site_blocked"
}
```

`extraction_log.json` would contain a single fatal error with `code: homepage_blocked_by_bot_detection`.

### Example 2: Partial extraction, LLM failed

```json
{
  "status": "partial",
  "extraction_confidence": 0.55,
  "output_paths": {
    "design_md": "/path/to/example/DESIGN.md",
    "design_json": "/path/to/example/design.json",
    "assets_dir": "/path/to/example/assets",
    "extraction_log": "/path/to/example/extraction_log.json"
  },
  "summary": {
    "urls_extracted": 4,
    "urls_blocked": 0,
    "assets_downloaded": 28,
    "gaps_count": 5,
    "inconsistencies_count": 0,
    "out_of_distribution": false
  },
  "next_action_suggested": "needs_re_extraction"
}
```

The DESIGN.md exists with accuracy tokens but no expression section. Confidence is low because expression coverage is 0.

### Example 3: Clean run

```json
{
  "status": "success",
  "extraction_confidence": 0.92,
  "output_paths": {
    "design_md": "/path/to/linear/DESIGN.md",
    "design_json": "/path/to/linear/design.json",
    "assets_dir": "/path/to/linear/assets",
    "extraction_log": "/path/to/linear/extraction_log.json"
  },
  "summary": {
    "urls_extracted": 6,
    "urls_blocked": 0,
    "assets_downloaded": 47,
    "gaps_count": 0,
    "inconsistencies_count": 1,
    "out_of_distribution": false
  },
  "next_action_suggested": "ready_for_generation"
}
```

One inconsistency was flagged (e.g. two card radius values) but didn't reduce confidence enough to warrant human review.
