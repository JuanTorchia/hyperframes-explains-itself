# Example index

The runnable examples live under [`experiments/`](../experiments). Start with:

- `001-media-timing`: HTML media timing and deterministic render.
- `008-captions-layer`: caption layers.
- `010-social-aspects`: landscape, portrait, and square outputs.

```bash
npm ci
npm run check
npm run experiment:media:check
```

Expected: HyperFrames lint and inspect succeed without rendering. Docker is required only for the matching `*:render` commands. Rendered evidence and limitations are indexed in [`evidence/README.md`](../evidence/README.md).
