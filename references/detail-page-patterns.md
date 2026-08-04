# Detail Page Patterns

Use these patterns as starting points for `zhuchao-shenghuodianqi-skill`. Adapt the structure to the lifestyle-appliance product, audience, source images, and user instructions.

## Ecommerce 9-Screen Product Detail Page

Default behavior:

1. Analyze product images, references, user copy, and specifications.
2. Describe the overall detail-page style.
3. Produce a complete written 9-screen plan and wait for user confirmation.
4. After confirmation, generate only screen 01 and screen 02.
5. Present screen 01 and screen 02 for style confirmation.
6. Generate the remaining screens only after confirmation.
7. Audit every final screen and deliver the approved image set.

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

The copy should be close to final visible Chinese copy. Keep confirmed facts separate from AI-inferred selling points and unknown parameters.

## Recommended Screen Order

1. Hero identity: product name/category, strongest promise, main product visual. For hair dryers, screen 01 should default to a model holding or raising the hair dryer as the hero pose.
2. Selling-point overview: 3-6 buyer-facing benefits.
3. Pain point: common need, frustration, or purchase reason.
4. Main function: strongest capability or most important use effect.
5. Product detail: structure, materials, controls, interface, texture, craft, or close-up evidence.
6. Parameters/specifications: confirmed specs, compatibility, package contents, or clearly marked placeholders.
7. Scenario: home, office, travel, outdoor, gifting, storage, commute, or category-specific use.
8. Trust/value/comparison: checklist, old-vs-new, before/after, bundle value, warranty, reviews, or proof points when supported.
9. Closing conversion: recap, final product display, CTA, package or set display.

## Copy Rules

- Screen 01 may use the strongest big-title treatment.
- Main title: use exactly one main title per screen, keep it within 2 lines, make it bold, and use high-contrast outline or shadow for readability.
- For cute, soft, feminine, Sanrio-style, or female-oriented IP detail pages, prefer bold rounded Chinese display fonts or rounded sans fonts for main titles. Use a product/IP-matching fill color with a thick light or white outer outline and a soft drop shadow to create a friendly, gentle feeling while keeping the title highly readable.
- Avoid harsh industrial, angular, or overly decorative main-title fonts for these IP pages unless the user requests a different brand mood. Keep outline and shadow clean; they should improve hierarchy and softness without becoming sticker-label typography.
- Subtitle: use one short explanatory line only, no more than 18 Chinese characters when possible.
- Selling-point cards: each card should contain only a short benefit title plus a very brief explanation. Do not add numbers.
- Parameter copy: arrange specifications, dimensions, model names, materials, package contents, or compatibility information as a table or list. Do not scatter parameter copy around the page.
- Later screens should vary copy rhythm: question-answer, annotation notes, short guide title, parameter table, comparison row, checklist, use-scene captions, or closing CTA.
- Do not make all screens read as `大标题 + 小标题 + 三个标签`.
- Do not repeat the same title structure on every screen.
- Do not invent exact specifications, certifications, medical effects, authorization claims, awards, discounts, barcodes, or manufacturer information.
- When only images are available, mark selling points as AI inferences and ask the user to review them before commercial use.

## Visual Rules

- Fixed generated size ratio is `9:16`.
- Keep product color, shape, proportions, texture, accessories, packaging, ports, buttons, and marks consistent.
- The scene/background may lean slightly rendered or stylized, including soft 3D/cartoon-rendered commercial environments, while foreground people, hands, hair, skin, and products stay realistic unless the user requests a fully illustrated direction.
- Keep background colors lighter, lower-contrast, and less saturated than the foreground people and products so the product remains the clearest subject.
- Prefer backgrounds with soft natural light gradients instead of flat single-color fills. Window light, curved light falloff, gentle vignette, soft shadow, and highlight-to-mid-tone transitions can create depth while keeping the background light.
- Avoid hard room-corner lines, ceiling seams, strong architectural edges, or flat photo-room backgrounds that make the scene feel like an ordinary room snapshot. If a room or vanity environment is used, soften or blur structural lines and let the light gradient carry the depth.
- Do not remove the indoor setting while softening it. For lifestyle appliances, keep at least 2-3 subtle indoor life anchors such as a vanity table, round mirror, dresser, skincare bottles, folded towel, bed fabric, curtain, cabinet, lamp, window frame, bathroom counter, or storage tray.
- Avoid outdoor-looking scenes for indoor lifestyle appliances unless the user explicitly requests outdoor use. Do not use open sky, garden, patio, outdoor sunlight, or a pure blue/white empty background as the main setting for hair dryers, electric toothbrushes, body scales, or similar home-use appliances.
- Identify the actual product color from the user's source image before choosing the palette. Do not assume a fixed product color such as pink, blue, white, black, or red.
- Build the color system around the current product: echo the product color or key IP/detail color in the dominant title/accent color, use neutral cream/white/beige or pale complementary support colors, and keep small accent colors restrained.
- Controlled color contrast is allowed when it improves foreground separation. Choose a light background hue that contrasts with the current product and skin tones: cool pale backgrounds can separate warm products/skin, while warm pale backgrounds can separate cool products. Keep contrast clean, shallow, and commercial rather than loud or decorative.
- Keep the first-view composition airy but product-led: reserve clean upper title space, place the product in a strong foreground layer, and use the model/background to frame and support the product.
- For model hero screens, make the product the closest and largest commercial subject. Use a "held toward camera" perspective when relevant: the hand/arm extends forward, the product sits closer to the viewer than the face, and the model/background stay slightly behind.
- Keep model action natural when using a close foreground product. The model should look relaxed and lifestyle-real: shoulders soft, torso not aggressively leaning toward the camera, elbow slightly bent, wrist neutral, hand naturally holding the product. Do not create a stiff arm-thrust pose, hunched shoulder, forced forward lean, or obvious "presenting the product to camera" gesture.
- Make the product large through camera distance, perspective, placement, and crop rather than through an unnatural pose. If the product needs more scale, move the product/camera closer or crop background/torso instead of pushing the whole model forward.
- Keep the main title strong but refined: leave enough top and side breathing room, avoid oversized text that crowds the frame, and use simple divider lines, small dots, or a thin model-name capsule only when they improve hierarchy. Do not turn these hierarchy details into sticker labels.
- Include varied product camera distances across the full set: mid shot for product-in-scene clarity, close shot for product presence and handling, and detail close-up or macro shot for materials, interfaces, texture, craft, or small features. Name the intended camera distance in each screen plan.
- Floating, exploded, or cutaway product views are not the default for lifestyle appliances. Use them only when the user explicitly asks for an internal-structure view or provides source material that supports it. Do not imply exact engineering, repairability, or verified component counts unless the user provides those facts.
- Each screen can be a standalone polished detail image. Do not require page continuity, top/bottom edge anchors, continuous backgrounds, or stitched long-image logic.
- Use big titles, small titles, arrows, callout bubbles, cards, icon bullets, comparison rows, annotation text, and parameter tables when useful.
- For six-grid selling-point layouts, do not put visible numbers in each grid cell. Prefer icons, short benefit titles, or concise callouts instead of `01`-`06`, circled numbers, or ordered numbering.
- Do not use sticker-label typography or sticker-tag layout.
- Do not include PVC figures, PVC dolls, blind-box figures, character figurines, or toy figurine props unless the user explicitly requests them.
- Avoid generic filler backgrounds that hide the product.
- Avoid sticker labels, messy small text, excessive decorations covering copy, cramped text, garbled Chinese, unreadable small copy, and repeated poster layouts.

## IP Style Rules

- Do not alter official IP character proportions, expressions, colors, costume details, or recognizable visual identity.
- Keep the product as the primary subject and the character pattern/IP artwork as secondary support. The IP element may decorate the product, background, packaging, or small scene accents, but it must not overpower the product.
- Do not generate non-existent character identities, invented official characters, fake collab characters, or new character variants unless the user explicitly requests an original non-official character.
- Do not imply authorization, official collaboration, licensing status, brand approval, edition number, or authenticity unless the user provides that information.
- Use IP style to strengthen ecommerce atmosphere and product recognition, not to turn the page into a pure character poster.

## Hair Dryer Rules

- Screen 01 should default to a model holding or raising the hair dryer as the hero pose, unless the user explicitly asks for a pure product/catalog shot.
- Keep the hair dryer in the foreground as the main product subject. The model supports scale, beauty atmosphere, and usage emotion, but must not hide the product.
- For hair dryer screen 01, make the product visually large and strongly foregrounded, comparable to the user's product-size reference. The hair dryer should read as the hero subject at first glance, not as a small prop in a model scene.
- For hair dryer screen 01, the dryer should have visual weight greater than or at least equal to the model's face. As a rough guide, the visible dryer should occupy about 40-55% of the canvas height, or an equivalently dominant foreground share based on crop. Avoid the product sitting near the face as a small side prop.
- Use a close hero composition where the full dryer or most of the dryer occupies a large vertical share of the image while keeping the outlet, handle, buttons, vents, print, and cord visible. If the model visually outweighs the product, enlarge the dryer, move it closer to camera, or crop the model.
- Large product scale must not mean covering the model's main expression. Keep the model's eyes, nose, mouth, and face emotion readable unless the approved plan intentionally crops the face. Place the dryer beside, slightly in front of, or lower than the face rather than directly blocking the face.
- Prefer a natural close-handheld pose: the model may sit, lean gently on bedding/vanity, or turn slightly toward the camera while holding the dryer in the foreground. Avoid an exaggerated forward reach, straight locked elbow, twisted wrist, or body posture that feels staged only to show the product.
- If preserving the full model makes the dryer too small, crop the torso/background first and keep the dryer large. Product scale has priority over showing more of the room or full body.
- Prefer the proven hero structure: big readable title above, large product pushed forward in the middle/lower area, model slightly behind or beside the product, and a softly rendered light-gradient background that adds space without stealing attention.
- Prefer the approved reference's visual balance: natural blue or pale contrasting background, soft window-light gradient, gentle foreground/background separation, visible model emotion, and a large product that feels held toward the viewer without pressing over the face.
- Use the approved lifestyle hero template when suitable:
  - Scene: indoor bedroom/vanity with a soft left-side round mirror or vanity table, subtle skincare bottles, pale bedding or knit fabric in the foreground, and a light window/frame or wall art on the right. Keep these anchors blurred and secondary.
  - Action: relaxed seated or gently leaning model, nearly front-facing with only a tiny natural head tilt, soft shoulders, gentle smile, eyes toward camera, natural hair movement, elbow slightly bent, wrist neutral, product held close but not thrust forward.
  - Composition: upper title area stays clean; product sits large in the left or center-left foreground; model face sits on the right middle area; product and face feel close but neither covers the other. Keep product visual weight at least comparable to the face.
  - Color: choose a light contrasting background according to the actual product color. A pale blue or blue-white gradient works especially well with warm skin, cream fabric, and pink/red product accents; for non-blue products, keep the same cool-vs-warm separation rather than forcing the product to blue.
  - Lighting: use soft window light, diagonal highlight falloff, gentle depth gradient, mild foreground shadow, and airy highlights on skin/product. Avoid flat all-pink scenes, flat solid backgrounds, or harsh room-photo lighting.
- Keep the scene clearly indoors with daily beauty-life details. A pale blue wall or window-light gradient is allowed only when paired with indoor anchors such as a vanity mirror, dresser, bedside fabric, curtain, skincare bottles, towel, lamp, or window frame.
- Use background/foreground color contrast deliberately after identifying the current product color. Choose a light hue that separates the model's skin tone and product from the scene, while keeping the product color or key detail color connected to the title/accent color.
- The model's hand should hold the handle naturally and show the product body, air outlet, buttons, lower intake/perforation area, IP print, and cord when these parts exist in the reference images.
- Use a beauty/hair-care atmosphere: flowing hair, soft fabric, gentle wind ribbon, dressing table, bedroom, bathroom vanity, or clean studio background depending on the product style.
- Do not change the supplied product color, handle shape, button count, outlet structure, printed character/IP art, lower vent pattern, or cord position.
- Do not invent performance claims such as negative ion amount, motor speed, temperature control precision, drying time, or wattage unless the user provides them.

## Post-Generation Audit

Check each generated screen for:

- Correct `9:16` ratio.
- Product identity consistency.
- For hair dryer screen 01, the image uses a model holding or raising the hair dryer unless the approved plan requested a pure product/catalog shot.
- For hair dryer screen 01, the product is large, foregrounded, and clearly the primary visual subject rather than a small handheld prop.
- For hair dryer screen 01, the dryer visual weight is greater than or at least equal to the model's face, with a close held-toward-camera perspective when a model is used.
- For hair dryer screen 01, the model action feels natural and relaxed, not like a stiff forward-thrust product presentation.
- For hair dryer screen 01, the large product does not block the model's eyes, nose, mouth, or main facial expression unless the approved plan intentionally crops the face.
- For hair dryer screen 01, the background has soft natural light gradients/depth and remains lighter than the foreground product and model.
- For hair dryer screen 01, the background avoids hard room corners, ceiling seams, and strong architectural edges that make the scene feel like a plain room snapshot.
- For hair dryer screen 01, the scene still reads as an indoor home/bedroom/vanity/bathroom setting with 2-3 subtle life anchors, not an outdoor portrait or empty blue backdrop.
- For hair dryer screen 01, the scene/action/color/light follow the approved lifestyle hero template when the task asks for that style: left/center-left large product, right-side relaxed face, subtle indoor anchors, cool-warm foreground separation, and soft window-light gradient.
- For hair dryer screen 01, any color contrast improves foreground separation and product focus rather than making the background dominant.
- The main title has clean breathing room, readable rounded/outlined styling when appropriate, and a refined subtitle/model-name hierarchy without sticker-label treatment.
- The full set includes mid shots, close shots, and detail close-ups/macro shots as planned.
- Floating, exploded, or cutaway product views appear only when explicitly requested or supported by user-provided source material.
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
