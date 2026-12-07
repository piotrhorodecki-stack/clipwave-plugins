# Brand Frames Standalone

The Brand Frames brand layer bundled with a copy of four skills from [HyperFrames](https://github.com/heygen-com/hyperframes) 0.10.20 by HeyGen, so the official plugin is not needed. Install either this or `brand-frames`, not both.

## Install

```
claude plugin marketplace add piotrhorodecki-stack/clipwave-plugins@add-brand-frames
claude plugin install brand-frames-standalone@clipwave
```

After this branch is merged into `main`, drop `@add-brand-frames`. Needs Node.js 22.19+ and FFmpeg. To turn off CLI telemetry: `npx hyperframes telemetry disable`.

## Changes to the copied files (Apache 2.0)

- Copied: `hyperframes`, `hyperframes-cli`, `hyperframes-registry`, `media-use`.
- Left out: the other skills, test files and the bundled `.mp3` sound effects (they are under the Pixabay licence, so get sounds from Pixabay or your own library).
- `hyperframes/scripts/plugin-cli.mjs`: pins CLI 0.10.20 for this plugin, because the original accepts only a plugin named `hyperframes`.
- Added: the `brand-frames` skill and manifest.

Updates from HeyGen do not arrive by themselves.

## License

Apache 2.0, see [LICENSE](LICENSE). HyperFrames is by HeyGen; this copy is not affiliated with or endorsed by HeyGen.
