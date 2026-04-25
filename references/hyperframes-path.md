# HyperFrames Path

Use HyperFrames when an HTML/CSS/GSAP motion layer should be previewed, snapshotted, or rendered into a video loop. It is especially good for this skill because cinematic site layers are often already HTML-shaped.

## Best Uses

- animated sign loops
- CRT screen loops
- curtain and light loops
- website-to-video previews
- social promos
- motion bumpers
- reusable background clips

## Why It Helps

- Same mental model as the website: HTML, CSS, GSAP.
- Can pre-render expensive decorative motion to keep the live site lighter.
- Can produce MP4/WebM loops and PNG snapshots.

## Setup Summary

Install skills:

```bash
npx skills add heygen-com/hyperframes --yes --global
```

Check:

```bash
node --version
npm --version
ffmpeg -version | sed -n '1p'
ffprobe -version | sed -n '1p'
npx hyperframes --version
```

Smoke project:

```bash
rm -rf /tmp/hyperframes-codex-smoke
npx hyperframes init /tmp/hyperframes-codex-smoke --example kinetic-type --non-interactive
cd /tmp/hyperframes-codex-smoke
npx hyperframes doctor
npx hyperframes lint
npx hyperframes render --quality draft --output /tmp/hyperframes-codex-smoke/smoke.mp4
npx hyperframes snapshot --frames 3
```

Use `snapshot`, not `inspect`, for HyperFrames v0.4.23.

## Authoring Rules

- Create or read `DESIGN.md` before composition work.
- Build static layout before animation.
- Use paused GSAP timelines.
- Register timelines synchronously: `window.__timelines["composition-id"] = tl`.
- Do not use `Math.random()`, `Date.now()`, `setTimeout`, async timeline construction, or infinite repeats.
- Do not manually call media play/pause/seek.
- Avoid CSS transform on elements GSAP also animates.

## FFprobe Fix

If render fails with missing FFprobe:

```bash
tmpdir=$(mktemp -d)
curl -L --fail 'https://evermeet.cx/ffmpeg/getrelease/ffprobe/zip' -o "$tmpdir/ffprobe.zip"
unzip -o "$tmpdir/ffprobe.zip" -d "$tmpdir"
install -m 755 "$tmpdir/ffprobe" "$HOME/.local/bin/ffprobe"
xattr -dr com.apple.quarantine "$HOME/.local/bin/ffprobe" 2>/dev/null || true
"$HOME/.local/bin/ffprobe" -version | sed -n '1p'
```

On Homebrew systems, prefer:

```bash
brew install ffmpeg
```
