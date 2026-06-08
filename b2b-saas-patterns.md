# B2B SaaS Patterns

This skill is tuned for B2B SaaS brand patterns. This file documents the characteristic patterns, used by:
- Stage 2 heuristics (classifying assets, assigning color roles, detecting button hierarchy)
- Stage 3 expression analysis prompts (asking the right questions for SaaS)
- Out-of-distribution detection (flagging sites that don't match)

These patterns are tendencies, not absolutes. Treat them as priors, not rules.

## Color patterns

**Typical palette structure:**
- 1 primary brand color (often saturated, used for CTAs and key brand moments)
- 1 secondary or accent (sometimes the same as primary, sometimes a contrasting color)
- Neutrals dominate: grays, off-whites, pure whites, near-blacks
- Semantic colors (red error, green success, yellow warning) often present but used sparingly on marketing pages

**Color usage tendencies:**
- Backgrounds are mostly surface neutrals (white, off-white, or near-black for dark mode)
- The brand's primary color is used *restrainedly* — typically only on primary CTAs and a few accent moments
- Section background shifts happen but are subtle (often alternating between pure white and a 5% gray)
- Strong colored backgrounds are uncommon outside of CTA banners

**Increasingly common:** dark mode as default or first-class alternative. Sites like Linear, Vercel, Cursor lean dark; sites like HubSpot, Asana, Notion stay light.

## Typography patterns

**Typical type pairings:**
- Sans-serif for everything (most common). Inter, Söhne, Söhne Mono variants, Geist, Aeonik, Untitled Sans, GT Walsheim.
- Sans + display sans for headings (e.g. Söhne Breit, Larsseit Display)
- Sans + display serif for editorial moments (Crosby, increasingly Stripe-style premium brands)
- Mono for code or technical sections (Berkeley Mono, JetBrains Mono, Geist Mono)

**Weight distribution:**
- Headings: often medium-bold (500–600), sometimes heavy (700–800) for impact brands
- Body: regular (400) is standard
- Buttons: medium (500) commonly

**Scale tendencies:**
- Hero headlines: 48–96px desktop, often fluid-scaling
- H2: 32–48px
- Body: 16–18px
- Modern brands favor *generous* heading sizes — display-scale headlines (>72px) on heroes are common

**Fluid type:**
- Increasingly common, especially for hero headlines
- `clamp()` is the modern standard
- A site using only static sizes is a signal of either older codebase or simpler design system

## Component shape patterns

**Radius tendencies:**
- Buttons: 4–8px is the modern standard. Sharper (2–4px) reads as serious/enterprise. Rounder (12px+) reads as consumer-y, rare in SaaS.
- Cards: 8–16px commonly
- Containers: 0–8px, often matching the card radius

**Container treatment:**
- Borders (often 1px subtle gray) are most common
- Shadows are used but trending out — heavy shadows feel dated
- Fills (colored backgrounds for cards) used selectively

**Button hierarchy:**
- Most common pattern: filled primary, outlined secondary, ghost tertiary
- Increasingly common: filled primary, ghost secondary (no outlined)
- Less common: gradient or shadow on primary (trending out)

## Density patterns

**Section padding:**
- Generous: 96–160px vertical on desktop is common for marketing pages
- Tighter (48–80px) for product/feature pages and dense B2B tools

**Content density:**
- Marketing pages: airy, often <0.5 content-to-whitespace ratio
- Pricing pages: denser, 0.5–0.7
- Documentation: densest, often >0.7

**Grid:**
- 1200px or 1440px max-width is the modern standard
- 1200px reads as classic SaaS, 1440px reads as more modern/expansive
- Gutters: 16–24px typical

**Section rhythm:**
- Most B2B SaaS pages alternate dense and airy sections intentionally
- Hero (airy) → feature grid (dense) → testimonials (airy) → pricing (dense) → CTA banner (airy)
- A page with uniform density across sections is a generic-AI tell

## Asset patterns

**Dominant asset types in B2B SaaS:**
- **Product screenshots** — the #1 asset type. Often shown in hero, then again in feature sections.
- **Customer logos** — almost universal "trusted by" section, usually near the top
- **Abstract graphics / illustration** — gradient meshes, geometric shapes, technical illustrations
- **Lifestyle photography** — used in some categories (HR tech, recruiting) but less common than product imagery
- **Icons** — heavily used for feature lists, almost always single-color and functional

**Where assets appear:**
- Hero: usually 1 product visual or 1 hero illustration
- Logo wall: shortly below hero
- Feature sections: 1 product screenshot or 1 illustration per feature, often
- Testimonials: small portrait headshots, sometimes
- Pricing: minimal imagery, usually
- Footer: simple

**Asset density:**
- *Sparse*: typography- and copy-heavy brands (e.g. Stripe Atlas, many AI dev tools)
- *Moderate*: most SaaS — assets in hero, feature sections, customer wall, testimonials
- *Heavy*: visual-product brands (design tools, creative SaaS), often with multiple product visuals per section

**Illustration style:**
- Technical/geometric is most common in dev tools and infrastructure
- Soft/friendly illustration in HR, ops, collaboration tools
- Abstract gradients and mesh patterns trending across all categories
- Hand-drawn or character illustration is less common, marks more consumer-leaning brands

## Out-of-distribution signals

When extracting, watch for these signals that a site is NOT B2B SaaS:

| Signal | Likely category |
|---|---|
| Heavy lifestyle photography of people | Consumer, HR (could go either way), retail |
| Editorial layouts with long-form text | Publishing, media, content brands |
| Physical product imagery | E-commerce |
| Booking flows, location pickers, calendars | Hospitality, services |
| Heavy use of food/beverage imagery | Food/beverage brands |
| Pricing in non-subscription terms (one-time, per item) | E-commerce |
| Multiple language toggles prominent | Global consumer brand |
| Multiple distinct "shops" or product categories | E-commerce |

If 2+ of these signals are present, flag as out-of-distribution and surface to the user before proceeding past Stage 2.

## Notable SaaS reference brands

For Stage 3 expression analysis, these brands serve as useful reference points (the model has seen them and can use them as comparative anchors):

| Brand | Notable for |
|---|---|
| Stripe | Premium feel, restrained color, editorial type, custom illustration, fluid type |
| Linear | Dark mode default, minimal palette, mono accents, technical aesthetic |
| Vercel | Geist typography, near-pure-monochrome with sparing accent, geometric grid layouts |
| Notion | Soft consumer-adjacent SaaS, friendly illustration, generous whitespace |
| HubSpot | Dense B2B marketing, orange CTA convention, heavier shadows, lots of asset variety |
| Asana | Bright accent (coral), people imagery, soft illustration, generous whitespace |
| Cursor | Dark mode, mono accents, dev-tool aesthetic, minimal imagery |
| Crosby | Display serif + sans pairing, editorial weight, restrained palette, sparse assets |
| Ramp | Premium fintech, restrained palette, dense data-feeling layouts |
| Airtable | Bright primary color, friendly illustration, customer logo heavy |

When analyzing a new brand, the model can implicitly compare: *"this brand is closer to Stripe in restraint, but closer to HubSpot in asset density."* That kind of triangulation produces more useful expression analysis than abstract description.
