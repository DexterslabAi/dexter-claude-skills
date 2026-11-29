---
name: cartoon-3d-svg
description: Create polished 3D-style SVG icons and cartoon characters with soft, rounded bodies, gradients and depth. Use when asked for icons, mascots, avatars, illustrations or characters for websites, dashboards, posters, thumbnails or slides.
license: MIT
---

# 3D Cartoon SVG Icons and Characters

Hand-built SVG that looks soft, dimensional and friendly, not flat clip art and never a stiff "wooden doll".

## 1. Shape language

- Build from **rounded primitives**: circles, ellipses and paths with smooth cubic curves.
- Characters are **chunky and appealing**: large head (about 40% of height), short rounded torso, tapered limbs with soft joints. No straight stick limbs, no rectangular bodies.
- Give limbs and torso gentle S-curves so the pose feels alive.
- Hands can be simplified mitts; feet are rounded ovals.

## 2. Fake 3D with layers

Every main shape gets three layers, in this order:

1. **Base fill:** a `radialGradient` with the light source at top left (`cx="35%" cy="30%"`), light tint to darker shade.
2. **Shadow:** a darker crescent on the bottom right, low opacity (0.2 to 0.35).
3. **Highlight:** a small white ellipse at top left, opacity 0.5 to 0.7, slightly blurred.

Add a soft **ground shadow**: a flattened ellipse under the object with `feGaussianBlur` and opacity around 0.25.

## 3. Colour

- Pick 2 or 3 main hues plus one accent. Each hue needs a light, mid and dark stop.
- Outlines are optional. If used, make them a darker shade of the fill, not black, at 2 to 3 px with `stroke-linejoin="round"`.
- Keep enough contrast to read on both light and dark backgrounds.

## 4. Faces

- Large, glossy eyes: dark ellipse plus one or two white specular dots.
- Small, simple mouth. A light blush ellipse on the cheeks adds warmth.
- **When working from a real person's photo, do not change their facial features.** Stylise the body and clothing only, and keep the face faithful.

## 5. Technical rules

- Use a `viewBox` (for example `0 0 256 256`) and no fixed width or height, so it scales.
- Put gradients and filters in `<defs>` with unique, prefixed IDs (`ic-rocket-body`) to avoid clashes when several SVGs share a page.
- Group parts with `<g id="head">`, `<g id="body">` so they are easy to animate later.
- Add `<title>` for accessibility.
- No external images or fonts. Keep files lean: remove unused defs.

## 6. Icon sets

- Same light direction, perspective, corner radius and palette across the whole set.
- Test at 24 px, 48 px and 256 px. Simplify detail that turns to noise at small sizes.

## Self-check

1. Does it look rounded and dimensional at a glance?
2. Is the light consistent from the top left?
3. Would any part read as a stiff or straight-limbed doll? If so, curve it.
4. Does it still read clearly at 48 px?
