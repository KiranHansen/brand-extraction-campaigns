# Accuracy Extraction (Stage 2)

This file specifies the deterministic extraction logic for each token family. Stage 2 is mechanical — no LLM judgment. Every value extracted should be traceable to a specific element or rule on the rendered page.

## General requirements

**Runtime:** Headless browser (Playwright or Puppeteer recommended). Static HTML fetching is insufficient because most B2B SaaS sites render content client-side.

**Viewport:** Default to 1440×900 desktop viewport. Capture mobile (390×844) separately if dark mode or significantly different mobile experience is detected.

**Wait conditions:** Wait for `networkidle` plus an additional 1–2 seconds for animation-triggered content. Sites with hero animations or scroll-triggered loads may need explicit wait conditions.

**Politeness:** Rate-limit asset downloads to 5 requests per second per origin. Respect `robots.txt`. Send a clear User-Agent identifying the extractor.

## 1. Colors

### What to extract

For each page, traverse the rendered DOM and collect computed style values:
- `color` (text color) of every text-bearing element
- `background-color` of every block-level element where it's not `transparent` or `inherit`
- `border-color` where borders are present
- `fill` and `stroke` on SVG elements
- All CSS custom properties defined on `:root` and major scope selectors (these often hold the brand's named colors)

### How to process

1. **Deduplicate** by hex value (normalize `rgb()`, `rgba()`, `hsl()`, named colors to lowercase hex).
2. **Frequency-rank** — count how many elements use each color.
3. **Filter noise** — drop colors that appear only once or twice unless they appear in specific high-signal locations (CTAs, logo).
4. **Cluster near-duplicates** — `#1A1A1A` and `#191919` are probably the same intended color. Cluster within a small Lab color distance threshold and pick the most common.

### Semantic role assignment

This is the heuristic step. Assign each clustered color to a semantic role based on where it appears:

| Role | Heuristic |
|---|---|
| `surface` | Most common background color on `<body>` and large containers |
| `on-surface` | Most common text color on `<body>` and paragraph elements |
| `primary` | The most distinct (non-neutral) color appearing on the most visible CTA above the fold |
| `secondary` | Second-most-common non-neutral color, or the color used for secondary CTAs |
| `accent` | A high-saturation color used sparingly (under 5% of color uses) in places like badges, links, or highlights |
| `error` / `warning` / `success` | If detected through semantic class names or specific patterns (red error states, etc.); otherwise omit |

If role assignment is ambiguous, do not silently pick. Add an entry to the `inconsistencies` block:
```yaml
inconsistencies:
  - dimension: color_role
    observed: "two candidate primary colors: #FF6B00 (used in 3 CTAs) and #2563EB (used in 5 CTAs)"
    canonical: "#2563EB"
    note: "Two colors compete for primary role; resolved by frequency."
```

### Dark mode

Detect dark mode by:
- Presence of `prefers-color-scheme` media queries in CSS
- Manual theme toggle controls in the UI
- Class names like `.dark-mode`, `.theme-dark`

If detected, extract the dark mode palette separately and include in the output under `colors.dark:` parallel to the light palette.

## 2. Typography

### What to extract

For each text-bearing element, capture:
- `font-family` (resolved to the actual loaded font, not just the stack)
- `font-size` (computed in px AND the authored value from the source CSS)
- `font-weight`
- `line-height`
- `letter-spacing`
- `text-transform`

Group by tag and role: `h1`, `h2`, `h3`, `h4`, `body`, `button`, `label`, `caption`.

### Detecting fluid typography

This is critical. A computed `font-size: 69.31px` doesn't tell you the type scale because the authored value might be `clamp(2.5rem, 5vw + 1rem, 5.5rem)`.

For each text element, also capture the *authored* CSS rule from the matched stylesheet. If the authored value contains `clamp()`, `vw`, `vh`, `vmin`, or `calc()` with viewport units, mark `fluid: true` in the output and record the authored expression.

Additionally, capture the rendered size at three viewport widths: 1440px (desktop), 1024px (laptop), 390px (mobile). This gives downstream generation the scale curve, not just one point.

### Font family resolution

A `font-family` stack like `"Inter", "Helvetica Neue", sans-serif` needs to be resolved to the *actually loaded font*. Inspect the document's loaded fonts (`document.fonts` in JS) and match.

For custom fonts loaded via `@font-face`, capture the font's source URL so downstream tools can identify it.

## 3. Component shapes

### What to extract

Sample at least 3 instances of each component type and extract:

| Component | Properties to capture |
|---|---|
| Button (primary) | `border-radius`, `border-width`, `border-color`, `box-shadow`, `padding`, `font-weight`, `text-transform` |
| Button (secondary) | Same as above |
| Card | `border-radius`, `border-width`, `box-shadow`, `padding`, `background-color` |
| Input field | `border-radius`, `border-width`, `border-color`, `padding`, `box-shadow` (for focus states) |
| Container | `border-radius` (if any), `max-width`, `padding` |

### Detecting buttons

Buttons aren't always `<button>` elements. Detect by:
- Tag: `<button>`, `<a>` with button-like class names (`btn`, `button`, `cta`)
- Computed style: elements with explicit padding, background-color, cursor:pointer, and rounded corners
- Position: prominent elements above the fold with CTA-like text ("Get started," "Book demo," "Try free")

### Detecting cards

Cards: block-level elements with padding, optional border or shadow, and grouped child content. Common in feature grids, testimonial sections, pricing tables.

### Inconsistency reporting

If buttons across the site use different radius values, report explicitly:
```yaml
inconsistencies:
  - dimension: button_radius
    observed: ["4px (primary CTAs, 8 instances)", "12px (secondary CTAs, 3 instances)"]
    canonical: "4px"
    note: "Two distinct button radius values observed."
```

Do this for every component property where inconsistency is detected.

## 4. Density

### What to extract

| Token | How to extract |
|---|---|
| `section-padding-y` | The vertical padding of `<section>` elements (top + bottom). Sample the most common value across sections. |
| `section-padding-x` | Horizontal padding of `<section>` elements. |
| `grid-max-width` | The `max-width` of the primary content container (often `1200px` or `1440px` for B2B SaaS). |
| `grid-gutter` | The `gap` or `column-gap` of grid layouts. |
| `component-padding` | Internal padding of cards, buttons, form fields. |

### Content-to-whitespace ratio

For each major section, compute a content-to-whitespace ratio:
- Total pixel area of the section
- Pixel area occupied by content (text + images)
- Ratio = content / total

This is a useful single-number indicator of density. B2B SaaS typically ranges 0.35–0.65; consumer brands often skew lower (more whitespace), dense B2B tools skew higher.

Capture per-section, then summarize:
- Average ratio across all sections
- Section-to-section variance (high variance = rhythmic; low variance = uniform)

### Section-to-section variation

Compare adjacent sections for density variation. B2B SaaS pages commonly alternate: dense (feature grid) followed by airy (testimonial section) followed by dense (pricing table). High variation indicates intentional rhythm; uniform density is a generic AI tell.

## 5. Assets

### What to download

Walk the DOM and collect:
- `<img src>` — raster imagery
- `<picture>` and `<source srcset>` — responsive images (pick the desktop variant)
- `background-image` URLs from computed styles
- Inline `<svg>` content
- `<link rel="icon">` and related favicon links

### Classification

Classify each asset by type using these heuristics:

| Type | Heuristic |
|---|---|
| `logo` | SVG or PNG in `<header>` or `<nav>`, or matching `class~="logo"` |
| `hero_imagery` | First large image (>600px in any dimension) above the fold |
| `product_screenshot` | Image showing a UI (high pixel variance, often with text overlays); B2B SaaS marker |
| `lifestyle_photography` | Raster image showing people, environments, or non-product subjects |
| `illustration` | SVG with multiple paths, or raster with clear illustrative style |
| `icon` | SVG smaller than 64×64, or PNG/SVG in a list/grid of similar-sized images |
| `customer_logo` | Image in a "logo wall" or "trusted by" section; usually grayscale or single-color |
| `decorative_graphic` | SVG abstract shapes, background patterns, geometric elements |

When classification is uncertain, mark as `unknown` rather than guessing.

### Download and storage

Download to a local `assets/` folder, organized by type:
```
assets/
├── logo/
│   └── logo.svg
├── hero/
│   ├── hero-1.jpg
│   └── hero-2.jpg
├── product/
│   └── screenshot-1.png
├── illustration/
├── icons/
└── customer_logos/
```

Record the relative path of each asset in the output's `assets:` section.

### Note on rights

The skill downloads brand-owned assets *for the purpose of the user generating their own landing page*. It is the user's responsibility to ensure they have rights to use the extracted assets. The skill is not a redistribution tool. Include a note in the output's metadata block:
> Extracted assets are stored locally for use in generation. Confirm usage rights before publishing generated output.

## Output of Stage 2

A single JSON file per extracted page, plus a populated `assets/` directory. The JSON is consumed by Stage 3 (expression analysis). Example structure:

```json
{
  "url": "https://example.com",
  "extracted_at": "2026-06-03T12:00:00Z",
  "viewport": "1440x900",
  "colors": { ... },
  "typography": { ... },
  "component_shapes": { ... },
  "density": { ... },
  "assets": [ ... ],
  "inconsistencies": [ ... ],
  "out_of_distribution_signals": [ ... ]
}
```

If multiple pages are extracted (Mode B or C), merge them after extraction:
- Tokens that match across pages are confirmed.
- Tokens that differ across pages are flagged as inconsistencies.
- Assets are collected from all pages, deduplicated by content hash.
