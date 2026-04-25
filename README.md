# Cinematic Site Builder

Codex skill for turning cinematic concept images or asset folders into layered, animated, interactive websites.

This skill is for websites that feel like living scenes: background plates, foreground props, portrait/person layers, clickable signs, CRT screens, CSS/JS motion, optional HyperFrames-rendered loops, and performance-safe implementation.

## What It Helps With

- Turn one strong concept image into a real website plan.
- Slice a scene into production layers.
- Decide what should be image, video, CSS, HTML, canvas, HyperFrames, or Remotion.
- Place real portraits or generate identity-preserving scene variants.
- Build clickable hotspots over cinematic plates.
- Keep real text and links accessible.
- Keep the site lighter by pre-rendering expensive decorative motion.

## Core Rule

If it is the world, it can be an image or video plate.
If it reacts to the user, keep it live in HTML/CSS/JS.
If it is expensive and decorative, consider pre-rendering it with HyperFrames.
If it is real website content, keep it as accessible HTML.

## Skill Files

- `SKILL.md` - main orchestrator.
- `references/asset-intake.md` - source asset intake and folder conventions.
- `references/identity-portraits.md` - real-person portrait workflow.
- `references/layering-and-hotspots.md` - scene slicing and clickable overlay patterns.
- `references/motion-budget.md` - live vs pre-rendered motion decisions.
- `references/hyperframes-path.md` - HyperFrames setup and render branch.
- `references/remotion-path.md` - when Remotion is the better tool.
- `references/implementation-checklist.md` - build and verification checklist.

## Install

Copy this folder into your Codex skills directory:

```bash
mkdir -p "$HOME/codex/skills"
git clone https://github.com/FuFicFac/cinematic-site-builder.git "$HOME/codex/skills/cinematic-site-builder"
```

Or clone it anywhere you keep Codex skills and point your runtime at that skill folder.

## Notes

This skill works best alongside frontend, animation, image generation, HyperFrames, and Remotion skills. HyperFrames is the default rendered-motion branch for HTML/CSS/GSAP cinematic site layers; Remotion is reserved for React-native, data-driven, narrated, captioned, or programmatic video work.
