# Motion Budget

## Core Split

Pre-render decorative and expensive motion.
Keep interactive and stateful motion live.

## Pre-render Candidates

- curtains
- smoke / atmosphere
- complex CRT loops
- elaborate sign shimmer
- transition bumpers
- looping background worlds
- long camera moves

## Keep Live

- hover states
- click/toggle states
- button depress effects
- small bulb flickers
- scanline overlays
- hotspot feedback
- nav and routing
- responsive layout changes
- lightweight particles if scoped and paused offscreen

## Performance Rules

- Start with one main hero loop, not five.
- Use posters for every video.
- Lazy-load below-fold media.
- Use WebM first, MP4 fallback.
- Respect `prefers-reduced-motion`.
- Pause canvas/video effects offscreen when practical.
- Animate `transform` and `opacity`, not layout properties.

## Decision Test

Ask:

- Does the user interact with it? Keep it live.
- Is it purely decorative and costly? Pre-render.
- Does it need editable text? Keep it HTML.
- Does it need exact identity? Use real sources or identity-preserving generation.
