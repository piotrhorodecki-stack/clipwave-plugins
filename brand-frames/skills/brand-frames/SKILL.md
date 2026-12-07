---
name: brand-frames
description: Brand layer for HyperFrames videos for Iron Archives, Rose Skin Rituals and ClearBiz. Use when a video, Short, Reel, title card, diagram or caption pass for one of these three brands should be made or rendered with HyperFrames.
---

# Brand Frames

This skill supplies the brand. HeyGen's `hyperframes` plugin supplies the video craft: the HTML contract, the CLI, the checks and the render.

## 0. Requirements

The official plugin must be installed:

```
claude plugin marketplace add heygen-com/hyperframes
claude plugin install hyperframes@hyperframes
```

Also Node.js 22.19+ and FFmpeg. If `/hyperframes` is not available, give these commands and stop. Read `/hyperframes` before editing any composition, and run the CLI the way it says.

## 1. Pick the brand

| Brand | Profile | Starter card |
| --- | --- | --- |
| Iron Archives | [references/iron-archives.md](references/iron-archives.md) | [templates/iron-archives.html](templates/iron-archives.html), 1920x1080 |
| Rose Skin Rituals | [references/rose.md](references/rose.md) | [templates/rose.html](templates/rose.html), 1080x1920 |
| ClearBiz | [references/clearbiz.md](references/clearbiz.md) | [templates/clearbiz.html](templates/clearbiz.html), 1080x1920 |

Pick from the request or the project files. If it is unclear, ask once with numbered options. Read only that profile. Profile rules win over style defaults, never over the HyperFrames render contract.

## 2. Make the video

1. Create the project: `hyperframes init <dir> --example blank --resolution portrait|landscape --non-interactive --skip-skills`.
2. Replace its `index.html` with the brand's starter card. Change copy in the variable defaults on the `<html>` tag and in the matching element text. The card is 5 seconds: for a longer film, move it into `compositions/` as the first scene, following the official skill.
3. Use only facts, figures and footage the user supplied or that you checked against a source.
4. Run `check`, then look at a `snapshot`, then show the preview. Render when the user approves or asked for the file.

On-screen and publish copy is in English. Talk to the user in the language they write in.

## 3. Rendering on a modest PC

On a machine with 8 GB RAM or integrated graphics:

- Close other heavy apps and render with `--workers 1`.
- Check with `--quality draft` first; render `--quality delivery` once, after approval.
- For a long film, test a part with `--start` and `--end`.
- `hyperframes cloud render` needs a sign-in and may spend credits. Use it only after the user agrees.
