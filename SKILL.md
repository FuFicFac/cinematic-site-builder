---
name: cinematic-site-builder
description: Turn a cinematic concept image or asset folder into a layered, animated, interactive website. Use when building sites that feel like living scenes: image/video plates, clickable hotspots, portrait/person insertion, CSS/JS motion, HyperFrames-rendered loops, optional Remotion video work, and performance-safe implementation.
---

# Cinematic Site Builder

Build websites from cinematic scenes, not flat page templates. The goal is a usable, accessible website that feels like a living set: background plates, people, signs, screens, props, lights, hotspots, and motion layers working together.

## Use When

- A user brings a concept image and wants it turned into an interactive site.
- A user has premade assets and wants them layered into a cinematic web page.
- A user wants signs, screens, props, portraits, or buttons in an image to become clickable/animated.
- A user wants loopable site assets such as CRTs, curtains, glowing signs, or scene transitions.
- A user wants to choose between live HTML/CSS/JS motion and pre-rendered media.

## Core Rule

If it is the world, it can be an image or video plate.
If it reacts to the user, keep it live in HTML/CSS/JS.
If it is expensive and decorative, consider pre-rendering it with HyperFrames.
If it is real website content, keep it as accessible HTML.

## Workflow

1. **Intake**
   - Identify whether the user has one concept image, a folder of assets, or both.
   - Ask for name/brand, target pages, must-have links, and any real identity assets.
   - Read `references/asset-intake.md` when asset sources are unclear.

2. **Slice The Scene**
   - Create a layer map: base plate, foreground, person/host, signs, buttons, screens, lights, particles, text, hotspots.
   - Decide image vs video vs CSS vs HTML for each layer.
   - Read `references/layering-and-hotspots.md` for the slicing pattern.

3. **Handle People Carefully**
   - If a real person appears, offer direct placement and generated-scene variants.
   - Preserve source files. Label generated identity assets clearly.
   - Generate no more than four portrait/site-role variants per first round.
   - Read `references/identity-portraits.md`.

4. **Budget Motion**
   - Keep live motion for interactions, hover states, click states, lightweight particles, and responsive behavior.
   - Pre-render complex decorative motion when it reduces browser work.
   - Read `references/motion-budget.md`.

5. **Choose Motion Tooling**
   - Default for this skill: website-native HTML/CSS/JS.
   - Use HyperFrames for HTML/CSS/GSAP motion layers, loops, bumpers, and website-to-video previews. Read `references/hyperframes-path.md`.
   - Use Remotion only when React/data-driven/narrated video composition is the better fit. Read `references/remotion-path.md`.

6. **Build The Site**
   - Keep real links and editable text in HTML.
   - Use semantic containers for hotspots, not fragile pixel-based image maps.
   - Respect mobile layouts and `prefers-reduced-motion`.
   - Read `references/implementation-checklist.md` before editing code.

7. **Verify**
   - Screenshot desktop and mobile.
   - Check text contrast, hotspot alignment, motion intensity, and video weight.
   - Confirm no source assets were overwritten.

## First Output Shape

For a new cinematic site project, produce:

- `asset-pack/<project>/` for references, prompts, roadmap, and specs.
- `assets/<project>/` for production-bound stills, overlays, video loops, posters, and source portraits.
- A layer/slicing map.
- A motion budget.
- An implementation checklist.
- A clear next build step.

## Subagent Pattern

When the user explicitly authorizes multiple agents:

- Explorer: inspect current site and recommend integration points.
- Worker: write asset prompts/specs in the asset pack.
- Explorer: produce slicing/hotspot map.
- Main agent: maintain creative direction, implement code, verify, and summarize.

Do not let workers edit overlapping code files unless their ownership is explicit.
