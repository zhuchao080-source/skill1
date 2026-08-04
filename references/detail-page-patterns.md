# Detail Page Patterns

Use these patterns as starting points for `zhuchao-shenghuodianqi-skill`. Adapt the structure to the lifestyle-appliance product, audience, source images, and user instructions.

## Default Detail Page Flow

Default behavior:

1. Analyze product images, references, user copy, and specifications.
2. Establish product DNA and claim-source categories.
3. Describe the overall detail-page style.
4. Produce a complete written 9-screen plan and wait for user confirmation.
5. After confirmation, generate only screen 01 and screen 02.
6. Present screen 01 and screen 02 for style confirmation.
7. Generate the remaining screens only after confirmation.
8. Audit every final screen and deliver the approved image set.

Default output:

- 9 screens by default.
- More screens only when the user requests them or approves an expanded plan.
- Fixed ratio: `9:16` for every generated screen.
- No long-scroll continuity requirement.
- No `1:3` spatial master requirement.

## Required Planning Fields

For each planned screen, provide:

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

The copy should be close to final visible Chinese copy. Keep confirmed facts separate from visible facts, reasonable inferences, and unknown parameters.

## Recommended 9-Screen Order

1. Hero identity: product name/category, strongest promise, main product visual. For hair dryers, screen 01 should default to a model holding or raising the hair dryer as the hero pose.
2. Selling-point overview: 3-6 buyer-facing benefits.
3. Pain point: common need, frustration, or purchase reason.
4. Main function: strongest capability or most important use effect.
5. Product detail: structure, materials, controls, interface, texture, craft, or close-up evidence.
6. Parameters/specifications: confirmed specs, compatibility, package contents, or clearly marked placeholders.
7. Scenario: home, bathroom, bedroom, vanity, travel, gifting, storage, or category-specific use.
8. Trust/value/comparison: checklist, old-vs-new, before/after, bundle value, warranty, reviews, or proof points when supported.
9. Closing conversion: recap, final product display, CTA, package or set display.

## Copy Rules

- Screen 01 may use the strongest big-title treatment.
- Main title: use exactly one main title per screen, keep it within 2 lines, make it bold, and use high-contrast outline or shadow for readability.
- For cute, soft, feminine, Sanrio-style, or female-oriented IP detail pages, prefer bold rounded Chinese display fonts or rounded sans-style titles.
- Subtitle: use one short explanatory line only, no more than 18 Chinese characters when possible.
- Selling-point cards: each card should contain only a short benefit title plus a very brief explanation. Do not add numbers.
- Parameter copy: arrange specifications, dimensions, model names, materials, package contents, or compatibility information as a table or list. Do not scatter parameter copy around the page.
- Later screens should vary copy rhythm: question-answer, annotation notes, short guide title, parameter table, comparison row, checklist, use-scene captions, or closing CTA.
- Do not make all screens read as `大标题 + 小标题 + 三个标签`.
- Do not repeat the same title structure on every screen.
- Do not invent exact specifications, certifications, medical effects, authorization claims, awards, discounts, barcodes, warranty, or manufacturer information.
- When only images are available, mark selling points as AI inferences and ask the user to review them before commercial use.

## Visual Rules

- Fixed generated ratio is `9:16`.
- Keep product color, shape, proportions, texture, accessories, packaging, ports, buttons, vents, brush heads, bases, cords, and marks consistent.
- The scene/background may lean slightly rendered or stylized, including soft 3D/cartoon-rendered commercial environments, while foreground people, hands, hair, skin, and products stay realistic unless the user requests a fully illustrated direction.
- Keep background colors supportive of the foreground people and products.
- Prefer backgrounds with soft natural light gradients instead of flat single-color fills.
- Avoid hard room-corner lines, ceiling seams, strong architectural edges, or flat photo-room backgrounds.
- Do not remove the indoor setting while softening it. Keep 2-3 subtle indoor life anchors for lifestyle appliances.
- Avoid outdoor-looking scenes unless the user explicitly requests outdoor use.
- Identify the actual product color from the user's source image before choosing the palette.
- Do not default every hero or lifestyle background to blue. Avoid green, mint, teal, or aqua-green unless explicitly requested.
- Keep the first-view composition airy but product-led: reserve clean upper title space, place the product in a strong foreground layer, and use the model/background to frame and support the product.
- For model hero screens, make the product the closest and largest commercial subject while keeping a natural action.
- Keep a small visible separation between foreground product and model face/body when both appear.
- Include varied product camera distances across the full set: mid shot, close shot, and detail close-up or macro shot.
- Floating, exploded, or cutaway product views are not the default for lifestyle appliances. Use them only when explicitly requested or supported by user-provided source material.
- Each screen can be a standalone polished detail image. Do not require page continuity, top/bottom edge anchors, continuous backgrounds, or stitched long-image logic.
- Use big titles, small titles, arrows, callout bubbles, cards, icon bullets, comparison rows, annotation text, and parameter tables when useful.
- For six-grid selling-point layouts, do not put visible numbers in each grid cell.
- Do not use sticker-label typography or sticker-tag layout.
- Do not include PVC figures, PVC dolls, blind-box figures, character figurines, or toy figurine props unless the user explicitly requests them.
- Avoid generic filler backgrounds that hide the product.

## IP Style Rules

- Do not alter official IP character proportions, expressions, colors, costume details, or recognizable visual identity.
- Keep the product as the primary subject and the character pattern/IP artwork as secondary support.
- Do not generate non-existent character identities, invented official characters, fake collab characters, or new character variants unless the user explicitly requests an original non-official character.
- Do not imply authorization, official collaboration, licensing status, brand approval, edition number, or authenticity unless the user provides that information.
- Use IP style to strengthen ecommerce atmosphere and product recognition, not to turn the page into a pure character poster.

## Hair Dryer Rules

- Screen 01 should default to a model holding or raising the hair dryer as the hero pose, unless the user explicitly asks for a pure product/catalog shot.
- Keep the hair dryer in the foreground as the main product subject.
- Product visual weight should be greater than or at least equal to the model's face without becoming oversized.
- As a rough guide, visible dryer should occupy about 35-45% of the canvas height, or an equivalently balanced foreground share based on crop.
- Product should be slightly forward and sharper than the model/background.
- Keep a small visible breathing gap between dryer and model face/body.
- Avoid exaggerated forward reach, straight locked elbow, twisted wrist, hunched shoulder, or forced forward lean.
- Prefer the proven hero structure: big readable title above, large product in the left or center-left foreground, model face on the right middle area, indoor lifestyle anchors, and soft window-light gradient.
- Do not change supplied product color, handle shape, button count, outlet structure, printed character/IP art, lower vent pattern, or cord position.
- Do not invent performance claims such as negative ion amount, motor speed, temperature control precision, drying time, or wattage unless provided.

## Post-Generation Audit

Check each generated screen for:

- Correct `9:16` ratio.
- Product identity consistency.
- Product is large, foregrounded, and clearly the primary visual subject when the screen requires it.
- For hair dryer screen 01, model holding/raising pose is natural and the dryer is not too small, too large, or visually glued to the model.
- Background has soft natural light gradients/depth and still reads as an indoor lifestyle setting.
- Main title has clean breathing room and readable rounded/outlined styling when appropriate.
- Full set includes mid shots, close shots, and detail close-ups/macro shots as planned.
- Floating, exploded, or cutaway product views appear only when explicitly requested or supported by source material.
- Approved selling point and copy alignment.
- Text readability and spelling.
- No unsupported claims.
- No sticker-label typography.
- No PVC figurine unless requested.
- IP characters or patterns preserve the provided/official visual identity and stay secondary to the product.
- Layout variety across screens.
- Product-revealing visuals.

## Delivery Checklist

- Use the user's destination when supplied; otherwise create a clearly named delivery folder under the current workspace.
- Include every final individual screen with sequential filenames.
- Include an optional combined preview only when useful or requested.
- Exclude failed or superseded variants unless the user asks for all iterations.
- Verify destination files before reporting the final folder.
