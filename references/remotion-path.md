# Remotion Path

Remotion is involved, but it is not the default path for cinematic websites.

## Use Remotion When

- The output is primarily a React-based video.
- The composition is data-driven.
- The project already uses React/Remotion.
- The user needs narrated explainers, chapter trailers, programmatic variants, captions, or precise video timelines.
- The video is the product, not just a site asset.

## Prefer HyperFrames When

- The motion layer is HTML/CSS/GSAP-native.
- The same layer might be used live on the site.
- The task is sign/CRT/curtain/site-loop rendering.
- The user wants website-to-video previews.

## Prefer Live Website Motion When

- The element is clickable, hoverable, focusable, responsive, or stateful.
- The text needs to stay editable or accessible.
- The motion is cheap enough for CSS/JS.

## Summary

For cinematic-site-builder:

- Website-native motion is first.
- HyperFrames is the default render/export branch.
- Remotion is the specialized React/video branch.
