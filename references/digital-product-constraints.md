# Digital Product Constraints

Use this reference for consumer electronics, accessories, personal-care appliances, and small home appliances. The goal is to keep generated visuals faithful to the photographed product.

## 1. Evidence priority

Resolve conflicts in this order unless the user explicitly says otherwise:

1. current product files supplied for this task
2. user-confirmed facts and corrections
3. visible structure in current product images
4. packaging or specification documents supplied for this task
5. style references, used only for the assigned visual role
6. cautious inference, clearly labeled and never rendered as fact without approval

Do not use a familiar category design to “complete” a missing port, indicator, accessory, model name, power value, or package item.

## 2. Product DNA record

Before planning, record the following where visible or confirmed:

| Layer | Examples |
|---|---|
| silhouette | outline, thickness, corner radius, handle, stand, head shape |
| proportions | body-to-base, cable-to-body, earcup-to-headband, nozzle-to-handle |
| material | matte plastic, gloss plastic, metal, fabric, silicone, transparent part |
| color | body, trim, cable, button, indicator, accessory, package |
| interfaces | number, type, location, orientation, spacing |
| controls | button, dial, switch, touch zone, indicator |
| marks | logo, model text, certification marks, decorative graphics |
| mechanism | hinge, fold, rotation, magnetic joint, removable part |
| accessories | only items visibly present or explicitly confirmed |

Classify each feature as `hard lock`, `soft preference`, or `unknown`.

### Hard locks

Hard locks normally include silhouette, visible port count and placement, control count and placement, mechanism, major color blocking, logo placement, and confirmed package contents.

### Soft preferences

Background, props, light, camera angle, surface, scene, particles, and decorative graphics may change when they do not obscure or contradict hard locks.

## 3. Prompt and compositing base

Every product-generation instruction should include:

- current product identity and category
- hard-lock description
- allowed camera and lighting changes
- assigned claim seed
- required view or detail
- forbidden mutations
- text handling method

Example structure:

```text
Use the current product reference as the only structural source.
Preserve: [silhouette, proportions, material, colors, ports, controls, marks].
Show: [approved view and claim seed].
May change: [background, surface, lighting, camera within limits].
Do not add, remove, duplicate, rotate, recolor, or relocate product features.
Keep dense Chinese copy out of the generated bitmap for later typesetting.
```

Prefer compositing a verified product cutout over regenerating the whole product when structural fidelity is at risk.

## 4. Category routes

These are inspection priorities, not automatic claims.

### Chargers and power adapters

- Lock plug type, fold mechanism, port count, port labels, seams, indicator, and body proportions.
- Do not infer wattage, protocol support, temperature, certification, or device compatibility.
- Show device combinations only when compatibility is confirmed.

### Power banks

- Lock port types, button, display or indicator, cable integration, edge shape, and thickness.
- Do not invent capacity, rated capacity, airline compliance, cycle life, charging speed, or simultaneous-output behavior.
- Treat built-in cables and adapters as present only when visible or confirmed.

### Cables

- Lock connector type at both ends, connector shell, cable texture, braid, length relationship, and included strap.
- Do not claim length, current, data speed, bend count, material formula, or protocol without evidence.
- Macro images must not silently change connector geometry.

### Earphones and headphones

- Lock earbud/earcup shape, stem, grille, controls, case hinge, headband, cushion, ports, and indicator.
- Do not infer codecs, noise reduction, battery life, driver size, latency, water resistance, or microphone count.
- A “commute” scene does not prove active noise cancellation.

### Speakers

- Lock grille pattern, driver visibility, control layout, ports, strap, feet, and body material.
- Do not invent power, frequency range, waterproof rating, stereo linking, battery life, or voice-assistant support.
- Sound-wave graphics are metaphors, not measurement evidence.

### Stands and mounts

- Lock joints, pads, clamp, magnets, base, rotation points, and load-bearing structure.
- Do not claim load capacity, angle range, magnetic strength, material grade, or device fit without evidence.
- Show only physically plausible angles for the visible mechanism.

### Fans, lamps, and desktop appliances

- Lock blade or grille, base, neck, controls, indicator, power interface, and moving joints.
- Do not invent airflow, noise, battery life, brightness, color temperature, timer, oscillation, or safety rating.
- Motion graphics must not imply an unconfirmed mechanical mode.

### Hair dryers and personal-care appliances

- Lock inlet, outlet, nozzle, handle, control placement, cable, attachments, and finish.
- Do not invent temperature, wind speed, ion count, motor speed, drying time, hair-care efficacy, or certification.
- Before/after efficacy imagery requires explicit evidence and suitable legal review.

## 5. Packaging and included items

Separate three roles:

- `product`: the purchased core item
- `included`: confirmed contents in the package
- `scene prop`: contextual object not included

Label props as non-included when a viewer could reasonably mistake them for package contents. Never convert a photographed prop into an accessory claim.

Do not reconstruct unreadable small print, barcodes, regulatory marks, serial numbers, or warranty terms.

## 6. Related image sets

### White-background image

- Use the correct current SKU.
- Use a clean neutral background and realistic contact shadow when the platform allows it.
- Do not add text, badges, props, accessories, or decorative effects unless the platform slot allows them.

### Main image

- Follow the target platform's current slot rules.
- Keep product recognition immediate.
- Never reuse a detail-page claim automatically; main-image text and props may be restricted.

### SKU image

- Show only the named color, model, bundle, or capacity.
- Use consistent camera, scale, crop, and lighting across variants.
- Do not create a colorway or bundle that the user has not confirmed.

The number of main, white-background, and SKU images is independent of the number of detail-page screens.

## 7. Digital-product audit

At native size, compare each output against current references:

- silhouette and proportions
- body and trim colors
- material response and surface finish
- port type, count, orientation, and location
- button, dial, display, indicator, grille, and seam
- logo and model placement
- mechanism and physically possible pose
- cable, attachment, case, and included items
- confirmed specification wording

If a feature is too small to verify, mark it uncertain and avoid highlighting it as proof.
