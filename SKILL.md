---
name: zhuchao-shenghuodianqi-skill
description: Build, redesign, plan, generate, review, and deliver image-led ecommerce product detail pages for lifestyle appliances, small home appliances, and personal-care electrical products. Use when the user provides product images, reference images, screenshots, product concepts, or asks to generate a new detail page, ecommerce listing long image, 9-screen product page, product sales page, visual polish, or product-detail image set for products such as hair dryers, electric toothbrushes, body scales, fans, humidifiers, beauty devices, and household appliances. The default workflow creates 9 vertical 9:16 detail screens and may increase the screen count when the user requests more screens.
---

# Zhuchao Shenghuodianqi Skill

## Overview

Use this skill to create product detail-page image sets for ecommerce. Prioritize accurate product identity, clear selling points, complete Chinese copy, and polished visual direction. Keep all product facts grounded in the user's material. Separate visible facts, reasonable creative inferences, and unknowns.

Read [references/lifestyle-appliance-constraints.md](references/lifestyle-appliance-constraints.md) when locking structure, scenes, product scale, model/hand use, and category-specific constraints for lifestyle appliances. Read [references/ip-style-guidance.md](references/ip-style-guidance.md) when a product includes Sanrio, PINGU, Disney, tokidoki, Brunch Brothers, Coca-Cola, or any other licensed IP / character artwork. Read [references/detail-page-patterns.md](references/detail-page-patterns.md) when planning the 9-screen structure, copy rhythm, layout variety, and post-generation audit.

Category focus:

- Use this version for lifestyle appliances, small home appliances, and personal-care electrical products such as hair dryers, electric toothbrushes, body scales, fans, humidifiers, beauty devices, and household appliances.
- Emphasize product-led lifestyle scenes, home/bathroom/bedroom/vanity use, hand or model interaction when relevant, soft natural lighting, clean hygiene/beauty/home comfort, and accurate product structure.
- Preserve indoor life atmosphere for lifestyle appliances. The scene should feel like a real home, bathroom, bedroom, vanity, or daily-use space, not an outdoor portrait, empty studio, or pure gradient background.
- Keep lifestyle atmosphere secondary to product scale. Indoor props and model styling should add life, but they must not shrink the product, crowd the foreground, or make the product feel like a small handheld accessory.

## Non-Negotiable Contract

When the trigger phrase is `生成新的生活电器详情`, treat the request as a new lifestyle-appliance detail-page project. Reset all previous product context unless the user explicitly says to continue the same product. Do not carry over the previous product's product DNA, SKU colors, IP, logo, artwork, packaging, accessories, parameters, claims, scene style, layout decisions, file names, output count, or correction history.

If the user asks to generate a new lifestyle-appliance detail page but provides no current product source, ask for product images, product files, or confirmed product information before producing product DNA. Do not fill the new project with information from the last product.

Default deliverable:

- 9 detail screens by default.
- More than 9 screens only when the user asks or the product needs additional approved sections.
- Fixed final image ratio: `9:16` for every screen.
- Sequential file names such as `product_screen_01.png` through `product_screen_09.png`.

## Execution Contract

Follow this order for image-led ecommerce detail-page requests:

1. Analyze the user's inputs and product DNA.
2. Describe the overall detail-page style first.
3. Fully list every planned screen before image generation, including each screen's selling point, big title, small title, visual direction, parameter copy, body copy, labels/callouts when useful, and risk notes.
4. Stop and wait for the user's confirmation or revision.
5. After confirmation, generate only screen 01 and screen 02.
6. Inspect screen 01 and screen 02 for product accuracy, text quality, visual style, hierarchy, and 9:16 framing.
7. Present screen 01 and screen 02 to the user and wait for style confirmation.
8. Generate the remaining screens only after the user confirms the first two screens.
9. Audit all final screens, save the approved image set, and report the output folder.

Do not generate final images before the user approves the full written plan. Do not treat silence, partial approval, or a generic "continue" as approval for a stage that has not been reviewed.

## Input Analysis

When the user provides product images, reference images, screenshots, copy, or specifications:

- Describe the visible product facts: category, shape, material, color, structure, controls, ports, accessories, packaging, and usage clues.
- Describe the reference style separately from the product facts.
- Identify confirmed facts from the user.
- Identify reasonable AI-inferred selling points and mark them as inferences.
- Identify unknown parameters that must not be invented.
- Briefly invite the user to provide confirmed selling points, specifications, functions, audience, or prohibited claims when missing. If the user does not provide them, continue with careful inferences and mark them for review.

Do not invent exact technical parameters, certifications, awards, medical effects, discount claims, brand partnerships, manufacturer details, authorization numbers, barcodes, or regulated claims.

## Product DNA

Before planning screens or writing prompts, establish a concise product DNA block. Include only current-request information and label unknowns clearly.

Include:

- Product name, category, brand/model when known.
- Product IP, visible character artwork, and target audience when known.
- Real product colors/SKUs and whether packaging/accessories exist.
- Overall silhouette, proportions, roundness, edge curvature, handle/nozzle/base relationship, and thickness.
- Front, back, top, bottom, left, and right structures when visible.
- Buttons, vents, nozzles, displays, indicators, brush heads, charging bases, feet, handles, cords, plugs, lids, tanks, or other fixed elements.
- Logo, pattern, surface-print area, material zones, and color zones.
- Lifestyle usage context: bedroom, vanity, bathroom, home, travel, storage, cleaning, beauty care, or daily-use scene.
- The easiest structure mistakes to make.
- Unknowns that must remain blank or be written as `以实际参数为准`.

Treat the product as one rigid model across the entire page. It may be scaled, rotated, lit, staged, or placed in a new scene, but it must not be locally stretched, flattened, re-proportioned, mirrored incorrectly, or redesigned.

## Claim Control

Think from the buyer's perspective before writing copy. Start with what the buyer wants to know, compare, or worry about for this lifestyle-appliance category, then map each point back to confirmed facts, visible facts, or careful category-level inference.

Classify every claim:

- `Confirmed`: supplied by the user, a spec table, packaging, manual, or source text.
- `Visible fact`: directly observable from images, such as color, shape, button count, vent, cord, brush head, display, or included accessory.
- `Reasonable inference`: soft category use case or buyer concern, such as home use, portability, storage, giftability, daily cleaning, grooming, or beauty atmosphere.
- `Unknown`: exact parameters, certifications, measured performance, medical effects, warranty, award, discount, authorization, or safety promise without source.

Use confirmed and visible facts freely. Use reasonable inference only as soft copy. Do not write unknowns as facts. Use `以实际参数为准` or reserve a replacement area when exact information is missing.

## Planning Output

Before generating images, output the planning content in this order:

1. `详情整体风格`
   - Visual tone, color system, lighting, product rendering style, background/material language, typography direction, and ecommerce platform feeling.
   - Describe the style as a complete system, not as isolated decoration.

2. `整套详情结构`
   - Default to 9 screens.
   - Add screens only when the user requested more or when an approved product narrative needs more space.
   - Use `9:16` as the fixed image ratio for every screen.

3. `逐屏完整文案与画面规划`
   For each screen, list:
   - `屏幕编号`
   - `核心卖点`
   - `大标题`
   - `小标题`
   - `参数文案`
   - `正文/说明文案`
   - `产品镜头`
   - `画面规划`
   - `文字排版`
   - `注意事项/未知风险`

Write the visible Chinese copy as close to final as possible. Do not leave vague placeholders such as "突出卖点" or "写几个参数" when the current product material supports a concrete draft.

## Screen Structure Guidance

Default 9-screen order:

1. Hero identity: product name/category, strongest promise, main product visual. For hair dryers, screen 01 should default to a model holding or raising the hair dryer as the hero pose.
2. Core selling points: a clear multi-point benefit overview.
3. Pain point or buyer problem: why the product is needed.
4. Main function or main benefit: the most important product capability in use.
5. Detail or structure breakdown: materials, components, interfaces, craft, texture, or build.
6. Parameter or specification screen: user-provided parameters, measured facts, compatibility, package contents, or safe placeholders.
7. Scenario screen: realistic use scene, lifestyle scene, travel, office, home, gifting, or other category-relevant context.
8. Trust/comparison/value screen: warranty, checklist, before/after, old-vs-new, bundle value, reviews, or proof points when supported.
9. Closing conversion screen: product recap, final reason to buy, CTA, package/set display.

Adapt the order when the product category or user request requires it, but preserve a clear buyer decision path.

## Visual And Typography Rules

- Use a polished ecommerce visual system with clear hierarchy.
- Keep product identity consistent across all screens: shape, color, material, proportions, logo/marks, ports, buttons, packaging, and included accessories.
- Use product-revealing visuals rather than generic decorative filler.
- The overall scene may lean slightly rendered or stylized, such as soft 3D/cartoon-rendered commercial backgrounds, while foreground people, hands, hair, skin, and products should stay realistic unless the user explicitly requests a fully illustrated style.
- Keep background and environment colors supportive of the foreground people and products. The background may use clear color contrast when it helps the product stand out, but it must not compete with, darken, or visually overpower the product.
- Prefer backgrounds with natural lighting gradients rather than flat single-color fills. Use window light, curved light falloff, gentle vignette, shadow, or highlight-to-mid-tone transitions to create depth while keeping the composition clean.
- Avoid hard room-corner lines, ceiling seams, strong architectural edges, or flat photo-room backgrounds that make the scene feel like an ordinary room snapshot. If a room or vanity environment is used, soften or blur structural lines and let the light gradient carry the depth.
- Do not remove the indoor setting while softening it. For lifestyle appliances, keep at least 2-3 subtle indoor life anchors such as a vanity table, round mirror, dresser, skincare bottles, folded towel, bed fabric, curtain, cabinet, lamp, window frame, bathroom counter, or storage tray.
- Avoid outdoor-looking scenes for indoor lifestyle appliances unless the user explicitly requests outdoor use. Do not use open sky, garden, patio, outdoor sunlight, or a pure blue/white empty background as the main setting for hair dryers, electric toothbrushes, body scales, or similar home-use appliances.
- Identify the actual product color from the user's source image before choosing the palette. Do not assume a fixed product color such as pink, blue, white, black, or red.
- Build the color system around the current product: let the dominant title/accent color echo the product color or key IP/detail color, use neutral or complementary color families as support, and keep small accent colors restrained.
- Controlled color contrast is encouraged when it improves foreground separation. Choose a background color family that contrasts with the current product and skin tones when needed, or choose a related color family when the product already has enough separation. Keep contrast commercial and product-focused rather than loud or decorative.
- Do not default every hero or lifestyle background to blue. Blue or blue-white is only one useful option for foreground separation, not a fixed template. Vary background color families according to the product and IP mood, such as ivory, cream beige, peach, blush white, lavender-gray, champagne, pearl white, or gray-white. Avoid green, mint, teal, or aqua-green background directions unless the user explicitly requests them.
- Avoid one-color repetition across the image set. If screen 01 uses a blue-toned background, later lifestyle or function screens should consider another compatible color family or a different material/light setup so the whole detail page does not feel like a blue template.
- Keep the first-view composition airy but product-led: reserve clean upper space for the main title, place the product in a strong foreground layer, and use the model/background only to frame and support the product.
- For first screens with a model, make the product the closest and largest commercial subject. Use a "held toward camera" perspective when relevant: the hand/arm can extend forward, the product sits closer to the viewer than the face, and the background/model stay slightly behind.
- For first screens with a model, push the product forward only to the balanced hero ratio shown in the user's approved reference: the product should be closer and slightly more visually important than the face, but it must not become oversized, cover too much of the model, or turn the image into an extreme product close-up.
- Keep model action natural when using a close foreground product. The model should look relaxed and lifestyle-real: shoulders soft, torso not aggressively leaning toward the camera, elbow slightly bent, wrist neutral, hand naturally holding the handle. Do not create a stiff arm-thrust pose, hunched shoulder, forced forward lean, or obvious "presenting the product to camera" gesture.
- Make the product large through camera distance, perspective, placement, and crop rather than through an unnatural pose. If the product needs more scale, move the product/camera closer or crop background/torso instead of pushing the whole model forward.
- Keep the main title strong but refined: leave enough top and side breathing room, avoid oversized text that crowds the frame, and use simple divider lines, small dots, or a thin model-name capsule only when they improve hierarchy. Do not turn these hierarchy details into sticker labels.
- Plan product camera distance across the whole set. Include mid shots, close shots, and detail close-ups/macro shots across the 9 screens, and name the intended camera distance in each screen plan.
- Floating, exploded, or cutaway product views are not the default for lifestyle appliances. Use them only when the user explicitly asks for an internal-structure view or provides source material that supports it. Do not imply exact engineering, repairability, or verified component counts unless the user provides those facts.
- Use typography systems such as big title, small title, annotation text, arrows, bubbles, cards, icon bullets, comparison rows, and parameter tables when useful.
- Main title: use exactly one main title per screen, keep it within 2 lines, make it bold, and use high-contrast outline or shadow for readability.
- For cute, soft, feminine, Sanrio-style, or female-oriented IP detail pages, prefer bold rounded Chinese display fonts or rounded sans fonts for main titles. Use a product/IP-matching fill color with a thick light or white outer outline and a soft drop shadow to create the friendly, gentle feeling shown in the user's reference while keeping the title highly readable.
- Avoid harsh industrial, angular, or overly decorative main-title fonts for these IP pages unless the user requests a different brand mood. Keep outline and shadow clean; they should improve hierarchy and softness without becoming sticker-label typography.
- Subtitle: use one short explanatory line only, no more than 18 Chinese characters when possible.
- Selling-point cards: each card should contain only a short benefit title plus a very brief explanation. Do not add numbers.
- Parameter copy: arrange specifications, dimensions, model names, materials, package contents, or compatibility information as a table or list. Do not scatter parameter copy around the page.
- When using a six-grid selling-point layout, do not add visible numbers to the six cells. Use icons, short benefit titles, or concise callouts instead of `01`-`06`, circled numbers, or ordered numbering.
- Do not use sticker-label typography or sticker-tag layout.
- Do not include PVC figures, PVC dolls, blind-box figures, character figurines, or toy figurine props unless the user explicitly asks for them.
- Do not require page-to-page visual continuity. Each screen may stand independently as a polished 9:16 detail image while still sharing the same overall brand style.
- Do not force long-scroll continuity, edge anchors, continuous backgrounds, or 1:3 spatial masters.
- Avoid making all screens the same `headline + subtitle + product hero` poster. Vary composition, information density, and copy rhythm.
- Keep text readable, correctly spelled, and professionally arranged. Avoid sticker labels, messy small text, excessive decorations covering copy, cramped text, broken Chinese, unreadable small copy, and repeating the same title structure on every screen.

## IP Style Rules

Use these rules when the product or reference material includes a known IP, licensed character, brand character, mascot pattern, or character illustration:

- Do not alter official IP character proportions, expressions, colors, costume details, or recognizable visual identity.
- Keep the product as the primary subject and the character pattern/IP artwork as secondary support. The IP element may decorate the product, background, packaging, or small scene accents, but it must not overpower the product.
- Do not generate non-existent character identities, invented official characters, fake collab characters, or new character variants unless the user explicitly requests an original non-official character.
- Do not imply authorization, official collaboration, licensing status, brand approval, edition number, or authenticity unless the user provides that information.
- Use IP style to strengthen ecommerce atmosphere and product recognition, not to turn the page into a pure character poster.

## Hair Dryer Rules

Use these rules when the product is a hair dryer, high-speed hair dryer, mini hair dryer, or styling dryer:

- Screen 01 should default to a model holding or raising the hair dryer as the hero pose, unless the user explicitly asks for a pure product/catalog shot.
- Keep the hair dryer in the foreground as the main product subject. The model supports scale, beauty atmosphere, and usage emotion, but must not hide the product.
- For hair dryer screen 01, make the product visually large and strongly foregrounded, comparable to the user's product-size reference: the hair dryer should read as the hero subject at first glance, not as a small prop in a model scene. Aim for a close hero composition where the full dryer or most of the dryer occupies a large vertical share of the image while keeping key details visible.
- For hair dryer screen 01, the dryer should have visual weight greater than or at least equal to the model's face without becoming oversized. As a rough guide, the visible dryer should occupy about 35-45% of the canvas height, or an equivalently dominant but balanced foreground share based on crop. Avoid both extremes: a small side prop and an oversized product that overwhelms the model.
- For hair dryer screen 01, prioritize an appropriate foreground push rather than maximum enlargement. The dryer should feel closer to the viewer than the face, shoulders, bedding, and room props, but the product-to-face proportion should stay close to the user's approved ratio reference.
- For hair dryer screen 01, after matching the approved balanced ratio, nudge the dryer slightly closer to the camera when possible so it reads a bit more forward and crisp. Improve product clarity through focus, lighting, and edge definition rather than by making the dryer dramatically larger.
- For hair dryer screen 01, if there is a tradeoff between showing more model/room and product scale, keep the product clearly primary while preserving a natural face, hand, shoulder, and lifestyle scene. Crop excess room first, but do not enlarge the dryer into a giant foreground object.
- Large product scale must not mean covering the model's main expression. Keep the model's eyes, nose, mouth, and face emotion readable unless the approved plan intentionally crops the face. Place the dryer beside, slightly in front of, or lower than the face rather than directly blocking the face.
- For hair dryer screen 01, leave a small but visible breathing gap between the hair dryer and the model's face/body. The product can be close and forward, but it should not visually stick to the cheek, shoulder, hair, or torso. Use a narrow strip of background/negative space, slight lateral offset, or depth separation so product and person read as two clean layers.
- For hair dryer screen 01, prefer a natural close-handheld pose: the model may sit, lean gently on bedding/vanity, or turn slightly toward the camera while holding the dryer in the foreground. Avoid an exaggerated forward reach, straight locked elbow, twisted wrist, or body posture that feels staged only to show the product.
- The model may appear large, but must not visually outweigh the hair dryer. If the product feels secondary, revise the composition by enlarging the dryer, moving it closer to camera, or cropping the model.
- If preserving the full model makes the dryer too small, crop the torso/background first and keep the dryer at the approved hero ratio. Product scale has priority over showing more of the room or full body, but the product must still feel proportionate to the model.
- For hair dryer screen 01, prefer the proven hero structure: big readable title above, large product pushed forward in the middle/lower area, model slightly behind or beside the product, and a softly rendered light-gradient background that adds space without stealing attention.
- For hair dryer screen 01, prefer the approved reference's visual balance: a blue or contrasting color-family background when suitable, window-light gradient, clear foreground/background separation, visible model emotion, and a large product that feels held toward the viewer without pressing over the face.
- For hair dryer screen 01, use the approved lifestyle hero template when suitable:
  - Scene: indoor bedroom/vanity with a soft left-side round mirror or vanity table, subtle skincare bottles, bedding or knit fabric in the foreground, and a window/frame or wall art on the right. Keep these anchors blurred and secondary.
  - Action: relaxed seated or gently leaning model, nearly front-facing with only a tiny natural head tilt, soft shoulders, gentle smile, eyes toward camera, natural hair movement, elbow slightly bent, wrist neutral, product held close but not thrust forward.
  - Composition: upper title area stays clean; product sits large in the left or center-left foreground; model face sits on the right middle area; product and face feel close but neither covers the other. Keep a small visible gap or depth break between the dryer and the face/body so the product is not glued to the model. Keep product visual weight at least comparable to the face.
  - Product scale: place the hair dryer closer to camera than the hand and face, but keep the product-to-face ratio similar to the user's approved reference. Product scale is a first-order constraint, but the target is balanced hero scale, not maximum enlargement.
  - Color: choose a background color family according to the actual product color. Blue or blue-white can work well with skin, cream fabric, and pink/red product accents, but do not use blue as the default every time. Also consider cream beige, ivory, peach, blush white, lavender-gray, champagne, pearl white, or gray-white when they separate the product and model while preserving a lifestyle feeling. Avoid green, mint, teal, or aqua-green backgrounds unless the user explicitly requests them. Keep the foreground/background separation principle rather than forcing any product into a blue scene.
  - Lighting: use soft window light, diagonal highlight falloff, gentle depth gradient, mild foreground shadow, and airy highlights on skin/product. Avoid flat all-pink scenes, flat solid backgrounds, or harsh room-photo lighting.
- For hair dryer screen 01, keep the scene clearly indoors with daily beauty-life details. A color wall or window-light gradient is allowed only when paired with indoor anchors such as a vanity mirror, dresser, bedside fabric, curtain, skincare bottles, towel, lamp, or window frame. The color family may be blue, ivory, peach, lavender-gray, cream, champagne, pearl white, gray-white, or another product-matching color family; do not make every first screen a blue room, and do not use green or mint-toned rooms unless the user asks for them.
- For hair dryer screen 01, use background/foreground color contrast deliberately after identifying the current product color. Choose a color family that separates the model's skin tone and product from the scene, while keeping the product color or key detail color connected to the title/accent color.
- The model's hand should hold the handle naturally and show the product body, air outlet, buttons, lower intake/perforation area, IP print, and cord when these parts exist in the reference images.
- Keep the hair dryer itself sharper than the model/background in screen 01. The outlet, metallic ring, buttons, printed IP artwork, handle logo, lower vent or connector, and cord should be recognizable without turning the whole image into a pure catalog close-up.
- Use a beauty/hair-care atmosphere: flowing hair, soft fabric, gentle wind ribbon, dressing table, bedroom, bathroom vanity, or clean studio background depending on the product style.
- Do not change the supplied product color, handle shape, button count, outlet structure, printed character/IP art, lower vent pattern, or cord position.
- Do not invent performance claims such as negative ion amount, motor speed, temperature control precision, drying time, or wattage unless the user provides them.

## Image Generation Workflow

After the user approves the complete written plan:

1. Generate screen 01 and screen 02 only.
2. Inspect them before presentation:
   - Ratio is 9:16.
   - Product identity matches the source material.
   - For hair dryer screen 01, the image uses a model holding or raising the hair dryer unless the approved plan requested a pure product/catalog shot.
   - For hair dryer screen 01, the product is large, foregrounded, and clearly the primary visual subject rather than a small handheld prop.
   - For hair dryer screen 01, the dryer visual weight is greater than or at least equal to the model's face, with a close held-toward-camera perspective when a model is used.
   - For hair dryer screen 01, the product has been pushed toward the viewer to the approved balanced ratio. If the dryer reads as a side accessory, normal handheld prop, smaller than the face, or oversized compared with the approved reference, revise or regenerate before presenting it.
   - For hair dryer screen 01, the product is slightly forward and sharper within the approved ratio: key product edges, outlet, buttons, printed IP artwork, handle logo, lower vent/connector, and cord are clearly readable while the model/background remain softer support.
   - For hair dryer screen 01, the dryer and model have a small visible separation. If the dryer touches or visually merges with the model's cheek, hair, shoulder, chest, or torso, revise the composition with lateral spacing, a depth break, or a slim negative-space gap.
   - For hair dryer screen 01, the model action feels natural and relaxed, not like a stiff forward-thrust product presentation.
   - For hair dryer screen 01, the large product does not block the model's eyes, nose, mouth, or main facial expression unless the approved plan intentionally crops the face.
   - For hair dryer screen 01, the background has natural lighting gradients/depth and supports the foreground product and model without overpowering them.
   - For hair dryer screen 01, the background avoids hard room corners, ceiling seams, and strong architectural edges that make the scene feel like a plain room snapshot.
   - For hair dryer screen 01, the scene still reads as an indoor home/bedroom/vanity/bathroom setting with 2-3 subtle life anchors, not an outdoor portrait or empty blue backdrop.
   - For hair dryer screen 01, the scene/action/color/light follow the approved lifestyle hero template when the task asks for that style: left/center-left large product, right-side relaxed face, subtle indoor anchors, cool-warm foreground separation, and soft window-light gradient.
   - For hair dryer screen 01, any color contrast improves foreground separation and product focus rather than making the background dominant.
   - The main title has clean breathing room, readable rounded/outlined styling when appropriate, and a refined subtitle/model-name hierarchy without sticker-label treatment.
   - Main text follows the approved plan.
   - The first two screens begin the approved camera-distance system and do not both use the same product distance unless the plan requires it.
   - Floating, exploded, or cutaway product views appear only when explicitly requested or supported by user-provided source material.
   - No unsupported claims appear.
   - No sticker labels are used.
   - No PVC figurine appears unless requested.
   - IP characters or patterns preserve the provided/official visual identity and stay secondary to the product.
   - Layout is not cramped and text is readable.
3. Present the first two screens and ask the user to confirm the style or request revisions.
4. If revisions are needed, revise the smallest responsible layer: copy, product constraint, layout, color, or visual prompt.
5. After the user confirms the first two screens, generate screens 03 through 09, or more screens if the approved plan contains more.
6. Audit every final screen before delivery.

## Revision Routing

- Copy problem: revise the approved written copy first, then regenerate or repair only the affected screen.
- Product drift: strengthen the product-reference constraint and regenerate only the affected screen.
- Layout problem: revise the screen's typography, module structure, density, or visual hierarchy.
- Style mismatch: revise the overall style description and regenerate the affected sample screens before continuing.
- Unsupported claim: remove or mark the claim as unconfirmed; do not hide it inside small text.
- Repeated layouts: vary composition and text structure while preserving the approved selling points.

## Delivery

Save the approved image set without asking for another destination when generation is complete. Use the user's provided destination if available. Otherwise create a clearly named delivery folder under the current workspace, such as `outputs/product-detail-page/<product-name>-<timestamp>/`.

Deliver:

- Every final individual screen with sequential filenames.
- A short audit note covering ratio, product consistency, text quality, unsupported claims, and requested restrictions.
- Optional combined preview only if useful or requested.

Verify every requested file exists in the delivery folder before reporting completion.

## References

Read `references/detail-page-patterns.md` when choosing ecommerce screen patterns, adapting the 9-screen structure to a product category, or reviewing whether a detail-page plan is complete.

## Repository

GitHub repository: https://github.com/zhuchao080-source/skill1.git
