# Implementation Checklist

## Before Editing

- Read current HTML/CSS/JS structure.
- Identify existing design tokens and naming patterns.
- Decide whether this pass is planning, assets, prototype, or production.
- Preserve user changes and source assets.

## Build

- Add semantic layer containers.
- Add real links/buttons for hotspots.
- Keep important text in HTML.
- Use CSS for simple glows, scanlines, flickers, hover states, and button presses.
- Use media assets for background plates and pre-rendered loops.
- Add posters/fallbacks for videos.
- Scope JS to the cinematic section.

## Accessibility

- Real links and buttons.
- Keyboard focus states.
- `aria-label` for decorative hotspots.
- Reduced-motion fallback.
- Do not make text unreadable over busy plates.

## Responsive

- Desktop can use the full scene.
- Mobile usually needs a simplified stack.
- Avoid full-image coordinate maps.
- Test at desktop and phone widths.

## Verification

- Screenshot desktop and mobile.
- Check no text overlap.
- Check click targets.
- Check video weight and loading.
- Check console errors.
- Confirm final assets live in `assets/<project>/`, not only a generated-image cache.
