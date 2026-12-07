# Brand Frames

A small brand layer on top of HeyGen's [HyperFrames](https://github.com/heygen-com/hyperframes) (HTML to MP4): looks, rules and a starter card for Iron Archives, Rose Skin Rituals and ClearBiz. It contains no HyperFrames code and needs the official plugin.

## Install

```
claude plugin marketplace add heygen-com/hyperframes
claude plugin install hyperframes@hyperframes
claude plugin marketplace add piotrhorodecki-stack/clipwave-plugins@add-brand-frames
claude plugin install brand-frames@clipwave
```

After this branch is merged into `main`, drop `@add-brand-frames`.

Needs Node.js 22.19+ and FFmpeg. To turn off HyperFrames CLI telemetry: `npx hyperframes telemetry disable`.

## Use

```
/brand-frames a vertical hook card for ClearBiz about monthly profit
/brand-frames an Iron Archives diagram of the Panther final drive
```

## License

MIT, like the rest of the repository. HyperFrames is Apache 2.0 and is installed separately.
