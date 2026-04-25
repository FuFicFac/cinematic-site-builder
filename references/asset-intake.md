# Asset Intake

## Input Modes

1. **Single concept image**
   - Treat as the visual north star.
   - Build a slicing map before generating or coding.

2. **Premade asset folder**
   - Inventory files by role: background, foreground, person, signs, props, loops, posters, UI.
   - Do not assume assets are production-ready. Check size, transparency, dimensions, and naming.

3. **Hybrid**
   - Use the concept image for style and the asset folder for real implementation.

## Asset Types

- **Background plate:** normal image/video; no green screen needed.
- **Foreground object/person:** transparent PNG/WebP, alpha video, or chroma-key source preferred.
- **Signs/buttons/screens:** can live inside the plate, but separate assets help if they need independent hover/click/motion.
- **Video loops:** use for atmospheric or complex decorative motion.
- **Website text/links:** keep as HTML unless purely decorative.

## Questions To Ask When Needed

- What is the site/page for?
- What name or brand should appear?
- Which parts must be clickable?
- Are any real people involved?
- Should the person be placed as-is, generated into the scene, or both?
- Which assets are final, references, or experiments?

## Folder Pattern

Use:

```text
asset-pack/<project>/
  README.md
  production-roadmap.md
  build-checkpoint.md
  briefs/
  source-prompts/
  generated-concepts/
  homepage-mockups/

assets/<project>/
  ASSET-INVENTORY.md
  source/
  stills/
  overlays/
  video-loops/
  posters/
  rejected-placeholders/
```

Never overwrite source assets. Copy them into `source/` and preserve originals.
