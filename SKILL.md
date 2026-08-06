---
name: zhuchao-ecommerce-detail
description: Plan, generate, audit, revise, and deliver Chinese ecommerce product detail pages from product photos, six-view references, packaging files, specifications, screenshots, or style references. Use for 淘宝详情页, 京东详情页, 电商长图, 商品详情页, 8-screen or 11-13-screen image sets, digital-product detail pages, product-DNA locking, staged image generation, stitched-preview QA, main-image/SKU/white-background extensions, or when the user says 生成新的详情页. Route by product category and platform, distinguish confirmed facts from inference, and preserve real product structure.
---

# Zhuchao Ecommerce Detail

Build one coherent buying narrative from current product evidence. Preserve the real product before optimizing style. Keep planning, approval, generation, audit, and revision traceable.

## Reference routing

Read only the references required for the current request:

- Read [references/detail-page-patterns.md](references/detail-page-patterns.md) for screen order, blueprint fields, copy variation, long-scroll continuity, masters, and audits.
- Read [references/digital-product-constraints.md](references/digital-product-constraints.md) for electronics, appliances, ports, buttons, hinges, cables, materials, packaging, white-background images, main images, and SKU images.
- Read [references/ip-style-guidance.md](references/ip-style-guidance.md) only when the product contains or requests a known IP, character, collaboration, or protected brand world.
- Read [references/platform-rules.md](references/platform-rules.md) when the target platform or deliverable set is known, including 淘宝, 天猫, 京东, Amazon, Shopify, or TikTok Shop.

Do not load every reference by default.

## Non-negotiable contract

For a standard image-led ecommerce detail page, use exactly two normal approval gates:

1. **Direction and blueprint approval**: confirm buyer angle, claim seeds, copy direction, style direction, screen plan, evidence, and unknowns.
2. **Visual sample approval**: confirm the visual master when used, screen 01, screen 02, optional two-screen stitched preview, and the audit.

After approval 2, generate the remaining screens, run the full audit, repair the smallest responsible layer, and deliver the approved files.

Stop at both gates. Add another approval only when a serious failure blocks safe continuation or the user changes the requested route.

Do not:

- inherit product DNA, SKU colors, IP, packaging, claims, or corrections from a previous product when the user says `生成新的详情页`;
- invent exact parameters, certifications, efficacy, discounts, awards, authorization, collaborations, reviews, sales figures, legal text, barcodes, or package small print;
- generate unrelated auxiliary websites, videos, presentations, scripts, or extra image sets unless requested;
- overwrite approved outputs while experimenting;
- treat independent screens as unrelated posters;
- change the approved blueprint silently during prompt writing.

## 1. Intake and source roles

Request only the minimum missing inputs that materially affect the result:

- product image, six-view reference, or other current product source;
- product name and category;
- confirmed selling points or specifications, if available;
- target platform and desired output count, if known;
- style reference, audience, prohibited claims, and IP authorization status, when relevant.

Classify every input by role:

- **structure source**: controls shape, proportions, interfaces, buttons, hinges, openings, cables, and accessory relationships;
- **surface source**: controls real color, material zones, artwork, logo, print area, and texture;
- **package source**: controls box shape, visible faces, artwork regions, and included items;
- **specification source**: controls exact parameters and supported claims;
- **style reference**: controls mood, palette, lighting, composition language, density, and typography hierarchy only;
- **user correction**: overrides earlier interpretation for the current product.

If the current request lacks a usable product source, stop and ask for one. Never substitute a previous product.

## 2. Facts, claims, and product DNA

Separate information into:

- `confirmed_fact`: supplied explicitly or supported by a reliable current source;
- `visible_fact`: directly observable in the current images;
- `reasonable_inference`: provisional buyer-facing interpretation that must be labeled for review;
- `unknown`: must remain blank, soft, or marked `以实际参数为准`.

Create one product DNA record before planning:

- silhouette and overall proportions;
- color and material zones;
- logo, artwork, and print orientation;
- interfaces, buttons, lights, screens, openings, vents, hinges, cables, and moving parts;
- packaging shape and supplied accessories;
- allowed transformations: whole-product scale, rotation, and viewpoint change only;
- forbidden transformations: local stretching, mirroring errors, redesign, deleted parts, extra parts, invented colors, and invented accessories.

For electronics or engineered products, load the digital-product reference and convert the DNA into prompt-ready positive and negative constraints.

## 3. Choose the route

Choose routes from evidence, not from a universal template:

- **Product-led route**: compact electronics, chargers, cables, stands, speakers, power banks, small desk accessories, or products whose main proof is structure and appearance.
- **Realistic-use route**: blow dryers, beauty appliances, wearable products, or products whose main proof depends on a hand, body, model, or real environment.
- **Mixed route**: realistic hero/use screens plus product-rendered structure, packaging, parameter, and SKU screens.

Do not force a model-use screen or backpack-portability screen when it does not fit the product. Make them required only when the category, buyer question, or user request supports them.

Choose the screen count and output slots from the target platform and product complexity. Use 8 screens as a lightweight default and 11-13 screens for information-dense Chinese ecommerce products when justified. Do not equate detail-page screen count with main-image count.

## 4. Direction package

Before drafting the final blueprint, present one concise direction package:

- target buyer and purchase context;
- 2-4 first-screen `claim_seed` values;
- copy tone and prohibited wording;
- visual route and why it fits the category;
- palette, lighting, typography direction, and layout rhythm;
- required proof screens and optional screens;
- confirmed facts, visible facts, inferences, and unknowns;
- target platform, dimensions, and proposed deliverables.

Ask for approval or corrections. Treat approved direction as the source of truth for the blueprint.

## 5. Blueprint

Build the complete screen-by-screen blueprint before image generation. Each screen must include:

- `slice_id`
- `buyer_question`
- `claim_seed`
- `screen_job`
- `evidence_type`
- `content_density`
- `layout_archetype`
- `copy_structure_pattern`
- `text_exact`
- `primary_module`
- `secondary_modules`
- `product_angle_reason`
- `product_scale_depth_reason`
- `product_background_relation`
- `top_edge_anchor`
- `bottom_edge_anchor`
- `risk_unknowns`

Screen 01 establishes product identity and 2-4 claim seeds. Every later screen must expand, prove, compare, or contextualize one of those seeds. If a later screen introduces an unrelated claim, revise the seed set or remove the screen.

Vary copy and layout by information task. Do not repeat `headline + subtitle + centered product + three badges` across the page. Use annotations, question-answer, macro proof, steps, scene captions, comparisons, checklists, parameter tables, package lists, and quiet transitions when appropriate.

Use screen 02 as a selling-point overview only when the platform and product benefit from it. A 2x3 proof grid is the default for Chinese digital-product pages with 5-6 supported points, not a universal requirement.

Audit the blueprint, then stop for approval 1.

## 6. Masters

After approval 1, create:

- **Text master**: exact visible copy, hierarchy, claim sources, placeholders, prohibited wording, and typography safety.
- **Visual master**: palette, lighting, materials, product scale rhythm, scene route, spacing, typography system, module language, icon/badge style, recurring motifs, and layout variation plan.
- **Product master lock**: prompt-ready product DNA and negative constraints.
- **Package master lock**: real package structure, artwork regions, included items, and no-AI-small-text rules.
- **Optional 1:3 spatial master**: continuity anchor for background world, lighting, perspective, motif flow, copy hierarchy, and section transitions. It is not a crop source or final deliverable.
- **IP master**: only for confirmed or visible IP projects; follow the authorization and supplied-asset rules in the IP reference.

Inspect every master. Revise before final slices when the product drifts, planned text disappears, the reference style is ignored, the page becomes unrelated posters, or unsupported claims appear.

## 7. Staged generation

Follow the approved blueprint exactly:

1. Generate screen 01 from the masters.
2. Generate screen 02 from the same product DNA and visual system.
3. Stitch screens 01-02 when useful.
4. Audit product structure, text, claim support, style match, layout variation, and edge continuity.
5. Present the visual master when used, both screens, optional stitched preview, and audit.
6. Stop for approval 2.
7. Generate the remaining screens only after approval.
8. Stitch the complete long page and run the final audit.

Use the platform's requested dimensions. For Chinese ecommerce when exact height is unknown, use 790 px wide slices or a tall generator ratio near 9:21. For square assets, use the platform requirement rather than a universal fixed size.

## 8. Related image sets

Plan main images, white-background images, SKU images, packaging lists, and A+ modules under the same product DNA, but generate only the sets requested or required by the target platform.

- Generate main-image counts from platform slots and user needs, not from detail-page slice count.
- Keep white-background images factual, uncluttered, and platform compliant.
- Generate one SKU image per confirmed real color or variant only.
- Recompose square images; never crop or squeeze a long slice into a square.
- Keep product, package, accessory count, and IP artwork consistent across all sets.

Read the platform and digital-product references before planning these sets.

## 9. Audit and revision routing

Fail a result for:

- wrong product proportions, structure, orientation, ports, buttons, hinges, cables, openings, material zones, artwork, package shape, accessories, or SKU colors;
- invented parameters, certifications, efficacy, authorization, awards, reviews, discounts, legal text, or bundle claims;
- unreadable or garbled critical text;
- copied reference text, official wordmark imitation, or unauthorized character artwork;
- repeated poster grammar, repeated adjacent copy rhythm, broken long-scroll continuity, weak hierarchy, or product/background contrast failure;
- a product angle or scale that does not prove the screen's claim.

Repair the smallest responsible layer:

- copy or claim problem -> revise `text_exact` or claim source;
- product problem -> strengthen product DNA and regenerate only the affected product area or slice;
- package problem -> revise the package lock;
- IP problem -> revise the IP master without changing product DNA;
- hierarchy problem -> revise that screen's modules and density;
- transition problem -> revise the smallest neighboring range;
- repeated layout problem -> revise the affected `layout_archetype` and `copy_structure_pattern`;
- whole-page style problem -> revise the visual master and dependent slices;
- narrative problem -> return to the blueprint.

Use full regeneration only when the approved story, product DNA, or visual master changes substantially.

## 10. Delivery

Save only approved outputs in a clear project folder. Include, when applicable:

- approved masters;
- sequential final slices;
- the early two-screen preview;
- the full-resolution stitched long image;
- requested main, white-background, SKU, package, or platform-module sets;
- a concise manifest of dimensions, image counts, confirmed sources, inferences, and unresolved placeholders.

Preserve accepted versions, exclude rejected variants by default, verify every reported file exists, and report the final folder path.
