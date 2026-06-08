# Brand Quality Scoring Rubric

This rubric evaluates AI-generated landing pages on **brand accuracy** (did we extract the right values?) and **brand expression** (did we apply them the way the brand does?). It is designed to be used alongside the `brand-extract-campaigns` skill — the skill produces the extraction; this rubric scores how well that extraction translates into a generated page.

Scored on a 1/3/5 scale per criterion, plus a binary "would you ship" judgment.

## How to use this rubric

1. Open the generated landing page and the source brand's actual website side by side.
2. Score each criterion independently. Don't let a strong score on one dimension inflate another.
3. For each score, the "3" anchor is the load-bearing one — it describes the most common state and is where scorers disagree most. If you're deciding between two scores, re-read the "3" anchor and ask whether the page is clearly above or below it.
4. After scoring all criteria, make the binary ship judgment. If you'd ship at a 3-average or wouldn't ship at a 5-average, name which criterion drove the decision.

The ship judgment is the actual quality signal. The 1–5 scores diagnose *why*.

---

## Brand Accuracy

*Did we extract the right values?*

### Color Extraction

**What it measures:** Are the primary, secondary, and accent colors on the page actually pulled from the brand?

| 1 | 3 | 5 |
|---|---|---|
| Colors are off-palette or wrong (wrong hex, generic substitutes). A designer comparing the page to the brand site would immediately spot the mismatch. | Primary color is correct. Secondary or accent colors are close but not exact (off by a noticeable shade, or one of the three is missing/substituted). | Primary, secondary, and accent colors match the brand's actual hex values. Light/dark variations are correctly chosen for the page context. |

### Typography Extraction

**What it measures:** Are the heading and body fonts on the page the brand's actual fonts?

| 1 | 3 | 5 |
|---|---|---|
| Wrong fonts (system fonts, generic substitutes, or fonts from a different brand). Heading or body or both are visibly off. | Right font families used, but with at least one wrong attribute: wrong weight on headings, wrong body weight, or default line-height instead of brand's actual line-height. | Heading and body fonts are correct. Weight, size, and line-height for at least the H1 and body match the brand's actual values within a reasonable tolerance. |

### Shape Extraction

**What it measures:** Are radius, button shape, and card shape on the page consistent with the brand's actual values?

| 1 | 3 | 5 |
|---|---|---|
| Radius is generic (defaults to 8px on everything) regardless of brand. Buttons and cards use AI-default shapes that don't match brand. | Radius is roughly right (sharp where brand is sharp, rounded where brand is rounded) but applied inconsistently — buttons match but cards don't, or vice versa. | Radius is correct and consistent across button, card, and container elements. Border treatment (presence/absence, width) matches brand. |

### Density Extraction

**What it measures:** Are the page's spacing values — section padding, component padding, and grid margins — pulled from the brand's actual spacing system?

| 1 | 3 | 5 |
|---|---|---|
| Spacing uses AI defaults (every section 80px padding, every card 24px padding) regardless of how the brand actually spaces things. A designer comparing the page to the brand site would see a totally different rhythm. | Section padding is roughly right (airy if brand is airy, compressed if brand is compressed), but component-internal padding doesn't match — e.g. cards or buttons feel tighter or looser than brand. | Section padding, component padding, and grid gutters match the brand's actual values within a reasonable tolerance. A designer placing the page next to the brand site sees similar vertical rhythm and similar internal breathing room. |

### Asset Extraction

**What it measures:** Did we capture the actual visual assets? (Logo, photography, illustration, iconography)

| 1 | 3 | 5 |
|---|---|---|
| Brand-owned assets are absent. The page uses generic stock photography, default icons, and AI-generated imagery instead of pulling from the brand's actual library. Or the logo is missing/wrong/low-quality. | Logo and at least one brand-owned asset type (photography or illustration or icons) is captured and used, but other asset types are substituted with generic equivalents. | Logo is correct. Photography pulled from the brand's actual library or we've generated believable placeholders. Illustration style matches the brand if applicable. Iconography matches the brand's icon set or style. The agent had access to brand-owned assets and used them. |

---

## Brand Expression

*Did we apply the values the way the brand does?*

### Color Application

**What it measures:** Is the color hierarchy (which colors do what work on the page) consistent with how the brand uses color?

| 1 | 3 | 5 |
|---|---|---|
| Colors are applied without hierarchy. Accent used as field, primary used as background tint, multiple competing accent colors on one page. A designer would say "they used all the brand colors at once." | Hierarchy is mostly right (right color for CTA, primary used for headlines) but with one clear violation — e.g. accent color used as a section background where brand never does, or two competing accent colors used in the same viewport. | CTA color matches brand convention. Accent color used sparingly and only where brand uses it. Backgrounds and fields use the colors brand uses for those roles. The page reads as a restrained application of the palette, not an exhaustive one. |

### Typographic Hierarchy

**What it measures:** Is the type scale and weight distribution consistent with how the brand uses type?

| 1 | 3 | 5 |
|---|---|---|
| Type scale is flat or inverted (H1 and H2 too similar, or body larger than H3). Weight distribution doesn't match brand (e.g. brand uses heavy headers but page uses regular weight everywhere). | Type scale is roughly right but with weak hierarchy in one or two places — e.g. H2 and H3 visually similar, or hero headline doesn't establish dominant scale. | Type scale matches brand's actual ratio (display sizes used where brand uses display, functional sizes used where brand uses them). Weight distribution matches — heavy where brand is heavy, light where brand is light. Hero headline has correct visual dominance. |

### Asset Presence and Treatment

**What it measures:** Are brand-quality assets present in the right places, and applied with the brand's characteristic treatment?

| 1 | 3 | 5 |
|---|---|---|
| Assets are missing where they would be expected (no hero image, no logo wall, no inline imagery on a brand that uses them heavily). Or assets are present but visibly generic/stock and off-tone for the brand. | At least one expected asset slot is filled with on-brand imagery, but the page is under-asset-ed compared to how the brand actually composes — e.g. brand uses lifestyle photography throughout, page only has a hero image. | Assets are present in the slots a designer would expect them, the imagery style matches the brand's (lifestyle vs. product vs. abstract vs. illustration), and asset density (how often assets appear) matches the brand's actual density. |

### Density Application

**What it measures:** Does the page's spacing rhythm — content-to-whitespace ratio and section-to-section pacing — match how the brand actually composes pages?

| 1 | 3 | 5 |
|---|---|---|
| Density is uniform and generic. Every section is the same height with the same padding, regardless of section role. Content-to-whitespace ratio doesn't match brand (e.g. brand crowds B2B value props, page leaves them airy; or brand uses generous editorial whitespace, page packs everything tight). | Overall density is close to brand but rhythm is flat. Sections don't vary in density to signal hierarchy — the hero, value prop, and footer all feel similarly weighted. Or one section breaks the rhythm (an unusually tight or loose section). | Density varies between sections in a way that creates rhythm and hierarchy. Hero sections breathe where the brand's heroes breathe. Dense sections compress where the brand compresses. Content-to-whitespace ratio matches the brand's overall feel — airy, packed, or rhythmic in the way the brand actually composes. |

---

## Would You Ship?

Binary: Y/N

If you'd ship at a 3-average or wouldn't ship at a 5-average, name which criterion drove the decision. The ship judgment is the actual quality signal; the 1–5 scores diagnose why.

---

## Not scored in this rubric

These are important but deliberately excluded from MVP scoring. Notes and observations are welcome.

- **Motion / Animation** — out of scope for current extraction
- **Voice & tone** — the skill captures visual identity, not copy voice
- **CRO patterns, editability, craft** — scored in the broader Campaigns evaluation rubric (see Cari's doc), not in this brand-specific rubric

---

## Reference: Brand Accuracy vs. Brand Expression

This table summarizes the dimensions. Use it as a quick reference when scoring.

| Dimension | Brand accuracy *(what the brand's values are)* | Brand expression *(how the brand applies those values)* |
|---|---|---|
| **Colors** | Primary, secondary, tertiary colors; color modes (dark/light) | Color hierarchy (accent vs. field vs. background); CTA color convention; accent restraint; background color rules |
| **Typography** | Fonts (heading, body, button); font attributes (size, weight, line-height, letter-spacing); fluid type detection | Type pairing (which face for which role); scale ratio; weight distribution; where display vs. functional sizes are used |
| **Density** | Grid (page margins, gutters, column widths); component padding; section padding | Content-to-whitespace ratio; content density; section-to-section variance |
| **Component Shape** | Radius; border treatment (width); shadow styles; button and card anatomy | Radius consistency across element types; container treatment (border vs. shadow vs. fill); button style hierarchy; elevation vs. flat surfaces |
| **Assets** | Logo; imagery; illustration; iconography | Asset placement (hero, inline, section dividers); asset density (heavy or light); photography style; illustration type; icon usage (functional vs. texture) |
