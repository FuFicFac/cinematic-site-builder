# Layering And Hotspots

## Layer Stack

Typical order:

1. Base stage/background plate
2. Readability gradient
3. Decorative motion/video loops
4. Midground props/screens
5. Person/host plate
6. Foreground objects
7. CSS glows, scanlines, bulb effects
8. Real HTML text and controls
9. Hotspot overlays
10. Ticker/nav/modal layers

## Slicing Map

For each scene element, define:

- name
- purpose
- source asset
- treatment: image, video, CSS, HTML, canvas, or JS
- desktop placement
- mobile behavior
- click/hover behavior
- fallback

## Hotspot Rules

- Prefer real `<a>` and `<button>` elements.
- Anchor hotspots to semantic containers, not full-image pixel coordinates.
- Keep hit areas generous.
- Use visible focus states.
- Add accessible labels when the visual object is decorative.
- Keep important CTA text in HTML.

## Avoid

- Fragile image maps tied to exact image dimensions.
- Baked-in long body text.
- Invisible links with no keyboard focus.
- Desktop-only hotspot alignment.

## Mobile

Mobile usually needs a different composition:

- title/sign first
- person/hero second
- screen links as stacked cards
- console shortened, simplified, or decorative
- heavy background loops swapped for posters when needed
