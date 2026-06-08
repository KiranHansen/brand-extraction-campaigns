# Expression Analysis (Stage 3)

Stage 3 takes the structured accuracy data from Stage 2 plus full-page screenshots of the extracted pages, and produces structured Markdown prose describing the brand's *application rules*.

This stage uses LLM judgment. The model running this skill IS the analyzer. Pass the inputs and run through the prompts below in order.

## Grounding rules

Before running any prompt, internalize these principles:

**1. Interpret evidence; don't invent.** The accuracy data and screenshots are the evidence. Every claim made in the expression analysis should be traceable to something visible. Avoid phrases like "the brand feels..." without grounding.

**2. SaaS-tuned interpretations.** Use the B2B SaaS patterns in `b2b-saas-patterns.md` as the default frame. When the site doesn't match those patterns, say so explicitly rather than forcing the interpretation.

**3. Confidence calibration.** If the screenshots and data are ambiguous on a question, say so. Output "Unclear from extracted data" is better than confident invention. The user will resolve ambiguity in Stage 4.

**4. Specificity over flourish.** "The brand uses accent color sparingly, restricted to primary CTAs and hover states on links" beats "The brand has a restrained, minimal feel." Prefer the first form throughout.

## Inputs to this stage

For each call, you have:
- The merged accuracy JSON from Stage 2 (all tokens, with frequency data)
- Full-page screenshots of each extracted page, at 1440px viewport
- The list of inconsistencies flagged in Stage 2
- The list of out-of-distribution signals flagged in Stage 2

## Prompt 1: Brand Overview

Generate a one-paragraph overview of the brand based on the screenshots and accuracy data.

**Prompt template:**
> Based on the following accuracy data and screenshots, write a one-paragraph overview of this brand's visual identity. Be specific: name the colors, fonts, density character, and asset style. Avoid marketing language. Write for a designer who will compose a landing page from this overview.
>
> Length: 3–5 sentences. Specific. Evidence-based.

**Example output style:**
> Crosby pairs a luxe display serif (Untitled Serif) with a utility sans for body, communicating editorial weight and legal-industry seriousness. The palette is restrained: a deep ink-black primary, a single warm clay accent used only on CTAs and interactive elements, and a warm off-white as the dominant surface. Density is generous and editorial; sections breathe and content-to-whitespace ratio sits around 0.4. Imagery is minimal — the brand leans on typography and a handful of customer logos for proof, with no lifestyle photography.

## Prompt 2: Color Application

Analyze how this brand uses color.

**Prompt template:**
> Looking at the screenshots and the color frequency data, answer these questions:
>
> 1. What's the color hierarchy? Which color does the brand use for primary CTAs? For secondary CTAs? For backgrounds? For accents/highlights?
> 2. Is accent color use restrained (used sparingly in specific places) or exhaustive (used throughout)?
> 3. Are there any background color shifts between sections, or is the page mostly one surface color?
> 4. Does the brand use light, dark, or mixed surfaces?
>
> Write your answer as 2–4 short paragraphs of prose. Be specific about *where* each color appears, not just *that* it appears.

## Prompt 3: Typographic Hierarchy

Analyze how this brand uses type.

**Prompt template:**
> Looking at the screenshots and the typography data, answer these questions:
>
> 1. What's the type pairing? (Which font for headings, which for body, which for buttons/labels?)
> 2. What's the scale ratio between heading sizes? (E.g. is H1 dramatically larger than H2, or are they close in size?)
> 3. How is weight distributed? (E.g. heavy headings + light body? Even weight throughout?)
> 4. Is typography fluid (scales with viewport) or static? If fluid, what's the scale range?
> 5. Does any typographic choice carry distinct brand meaning? (E.g. a display serif on an otherwise sans-serif page signaling editorial weight.)
>
> Write your answer as 2–4 short paragraphs of prose.

## Prompt 4: Density Rhythm

Analyze the brand's spatial character.

**Prompt template:**
> Looking at the screenshots and the density data, answer these questions:
>
> 1. Overall, is the brand airy or compressed? Use the content-to-whitespace ratio as a starting point.
> 2. Does density vary between sections (dense feature grids next to airy testimonials, for example), or is it uniform across sections?
> 3. What's the section padding rhythm — generous gaps between sections, or tight transitions?
> 4. How does component-internal density (card padding, button padding) compare to section-level density? Sometimes brands are airy at the section level but tight at the component level.
>
> Write your answer as 2–4 short paragraphs of prose. Avoid using the word "density" as a vague catch-all — be specific about which kind of density you're describing.

## Prompt 5: Component Shape Consistency

Analyze the brand's component vocabulary.

**Prompt template:**
> Looking at the screenshots and the component shape data, answer these questions:
>
> 1. Is the radius consistent across buttons, cards, and containers, or does the brand vary radius by element type? (E.g. rounded buttons but sharp cards.)
> 2. What's the primary container treatment — borders, shadows, fills, or a combination?
> 3. What's the button hierarchy? (E.g. filled primary, outlined secondary, ghost tertiary? Or some other pattern?)
> 4. Does the brand use elevation (shadows) prominently, or does it prefer flat surfaces?
>
> Write your answer as 2–4 short paragraphs.

## Prompt 6: Asset Treatment

Analyze the brand's use of imagery.

**Prompt template:**
> Looking at the screenshots and the assets data, answer these questions:
>
> 1. What's the dominant asset type? (Product screenshots, lifestyle photography, illustration, abstract graphics, customer logos, or some combination.)
> 2. Where do assets typically appear? (Hero, inline within sections, as section dividers, in customer logo walls, etc.)
> 3. How asset-heavy is the brand? (Sparse — only a few key images; moderate — assets in major sections; heavy — assets throughout.)
> 4. What's the visual style of the imagery? (E.g. high-contrast product shots, soft lifestyle photography, technical illustration, abstract gradients.)
> 5. Are there any notable patterns in aspect ratios, crops, or treatments?
>
> Write your answer as 2–4 short paragraphs.

## Output of Stage 3

A single Markdown document containing:
- The Overview paragraph (Prompt 1)
- Five expression sections (Prompts 2–6), each populated with the prose from that prompt

This is the *proposed* expression layer. It will be reviewed by the user in Stage 4 before being finalized.

Save as a draft file. Do not write the final DESIGN.md until Stage 4 is complete.

## A note on screenshots

Stage 3 ideally has rendered screenshots of each extracted page available as image inputs to the model. If screenshots are not available (e.g., the runtime environment cannot pass images), Stage 3 should be marked as degraded and the user notified: *"Expression analysis is running without screenshot input. Output will be based on extracted data only and may miss visible patterns. Continue?"*

In that degraded mode, Stage 4 review becomes more important — the user is doing more of the interpretive work the model would otherwise do.
