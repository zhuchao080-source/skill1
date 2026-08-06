# Detail Page Patterns

Use this reference for screen planning, long-scroll continuity, masters, copy rhythm, staged generation, and audits. Platform-specific output rules live in `platform-rules.md`.

## 1. Choose a narrative length

Screen count follows evidence and buying complexity, not a fixed template.

### Compact 8-screen route

1. Hero promise and product identity
2. Supported reasons-to-buy overview
3. Primary benefit proof
4. Secondary benefit or scenario
5. Structure, material, or interaction detail
6. Usage scene or comparison
7. Package, compatibility, or decision support
8. Closing recall and action cue

Move, merge, or remove screens when evidence does not support them. Do not stretch one claim across multiple screens just to reach eight.

### Expanded 11–13-screen route

Use when the product has several independently supported benefits, a more complex decision, or platform needs that justify the length.

1. Hero
2. Overview
3–5. Core benefit sequence
6–7. Structure and interaction details
8–9. Scenarios, compatibility, or comparison
10. Package and specification support
11. Trust and closing
12–13. Optional category-specific decision support

Optional screens must add a new decision-relevant role. They are not filler.

## 2. Build claim seeds before copy

A `claim_seed` is the smallest supported buying reason that a screen must communicate. It keeps the page coherent while allowing copy variation.

For each screen record:

- `claim_seed`: one short supported idea
- `evidence`: confirmed source or visible product evidence
- `confidence`: confirmed, visible, inference, or unknown
- `screen_role`: why this screen exists in the buying journey
- `handoff_in`: what the previous screen leaves unresolved
- `handoff_out`: what the next screen should continue

Bad sequence:

```text
屏 03：强劲性能
屏 04：性能强劲
屏 05：更强性能
```

Better sequence:

```text
屏 03：接口角色与使用价值
屏 04：体积或收纳价值
屏 05：多设备场景决策
```

## 3. Blueprint fields

The direction package and every screen blueprint should be traceable. Recommended fields:

| Field | Purpose |
|---|---|
| screen_id | Stable order and filename |
| screen_role | Role in the buying journey |
| claim_seed | One supported message |
| evidence | Source for the message |
| headline | Main copy; draft or approved |
| support_copy | Optional explanatory copy |
| product_view | Front, side, detail, exploded, in-use, package |
| visual_structure | Hero, split, grid, close-up, scene, comparison |
| continuity_anchor | Color, curve, line, object, crop, or light handoff |
| text_zone | Protected copy region |
| forbidden_content | Unsupported claims and unwanted elements |
| status | Draft, approved, generated, audited, revised |

Copy should be written from the blueprint, not used to silently rewrite it.

## 4. Copy rhythm

Vary function, sentence structure, and density across screens.

Useful copy roles:

- identity: what the product is
- value: what changes for the buyer
- proof: what visible structure or confirmed fact supports it
- scenario: where the value matters
- decision support: compatibility, package, size, color, or use condition
- recall: the final reason to remember the product

Avoid:

- repeating the product name in every headline
- three consecutive slogans with no proof
- unsupported superlatives such as “最强”“零噪音”“绝对安全”
- tiny paragraphs rendered inside generated images
- copying exact text from a style reference unless the user owns and requests it

Keep long specifications, policy text, or precise tables as editable layout text when possible.

## 5. Layout archetypes

Choose a small visual grammar and repeat it with variation:

- **Hero focus**: dominant product, short promise, generous negative space
- **Feature split**: product or detail on one side, copy and proof on the other
- **Macro proof**: close-up of material, port, control, hinge, texture, or accessory
- **Scenario frame**: product in a plausible context with the product still dominant
- **Comparison frame**: only with supported, fair, clearly labeled dimensions
- **Decision grid**: compatibility, package, color, or structured reasons-to-buy
- **Closing echo**: return to the opening shape, color, or light cue

Do not treat every screen as a centered product poster. Alternate scale, crop, copy position, and visual density while preserving the master.

### Conditional overview grid

A `2 × 3` overview grid is useful for Chinese digital products only when five or six supported reasons-to-buy can be stated clearly. It is not a universal requirement. Use fewer cells, another layout, or no overview when evidence is weaker.

## 6. Visual master

Create a master when several screens must share one visual world. A master may define:

- background color and material
- key light direction and shadow softness
- product rendering scale
- headline and body hierarchy
- corner radius, rule, icon, and card language
- continuity anchors entering and leaving the canvas
- safe zones for product, text, and crop

For long-scroll work, a vertical master around `1:3` is often useful for testing atmosphere and edge handoffs. It is a planning aid, not a required final aspect ratio.

The master must preserve product DNA. Do not approve a beautiful master that already changes ports, buttons, colors, marks, proportions, or included accessories.

## 7. Long-scroll continuity

Continuity should survive stitching without forcing every screen to look identical.

Use at least two of these across neighboring screens:

- shared background family
- light direction
- edge-entering curve, beam, surface, or object
- consistent product rendering character
- recurring material or texture
- controlled alternation of left/right text zones
- scale transition from hero to detail to scene
- closing visual echo

Record each screen's top and bottom edge intent. A continuity anchor may end, but it should end deliberately.

Never solve continuity by making every screen the same composition.

## 8. Staged generation

### Before approval 1

Produce only analysis, direction, facts, DNA, unknowns, and the blueprint.

### Before approval 2

Generate or prepare:

- the visual master when useful
- screen 01
- screen 02
- an optional two-screen stitched preview
- an early audit

### After approval 2

Generate the remaining screens in small batches. Audit each batch before moving on. Preserve approved files and create revisions with clear suffixes.

## 9. Audit model

Audit at native size and in a stitched preview.

### Evidence audit

- Every factual line has a source.
- Inferences are labeled or removed.
- Unknown parameters are not rendered as facts.
- Comparison targets and dimensions are fair and explicit.

### Product audit

- Shape, color, proportions, material, mark, interface, controls, and accessories match the current product.
- No former project, wrong SKU, extra port, duplicated button, invented screen, or changed package has leaked in.

### Text audit

- Chinese characters are correct and legible.
- No repeated, missing, mirrored, fused, or hallucinated glyphs.
- Headlines remain readable at expected viewing width.
- Dense copy is kept editable where appropriate.

### Layout audit

- Product and copy do not collide.
- Important content stays inside safe zones.
- No accidental dead area, crowded edge, or inconsistent alignment.
- The stitched page has an intentional density rhythm.

### Continuity audit

- Adjacent edges, light, color, and visual anchors hand off cleanly.
- Screen order still matches the buying narrative.
- The closing screen recalls the opening without duplicating it.

### Export audit

- Filenames, order, dimensions, color profile, format, and requested variants are correct.
- Main images, white-background images, SKU images, and detail screens are delivered as separate roles.

## 10. Minimal revision routing

Classify each failure before changing anything:

| Failure layer | Repair target |
|---|---|
| fact | source table, claim seed, copy |
| product | product render or composite only |
| text | editable text layer or typography pass |
| layout | position, scale, crop, spacing |
| style | master tokens, light, material, color |
| continuity | top/bottom edge anchors and stitched sequence |
| export | output settings and filenames |

Rebuild a whole screen only when the responsible layer cannot be isolated. Rebuild the full set only when the approved master or narrative is fundamentally wrong.
