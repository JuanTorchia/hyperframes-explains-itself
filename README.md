# hyperframes-explains-itself

[![CI](https://github.com/JuanTorchia/hyperframes-explains-itself/actions/workflows/ci.yml/badge.svg)](https://github.com/JuanTorchia/hyperframes-explains-itself/actions/workflows/ci.yml) [![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

Use HyperFrames to explain HyperFrames.

**Result:** versioned HTML sources, experiments, rendered MP4 evidence, and publication notes reproduce the tutorial claim. Start with the [example index](examples/README.md).

This repository is a public, reproducible tutorial project. The experiment is to create a short technical video about HyperFrames using HyperFrames itself, while documenting the real setup, prompts, commands, decisions, mistakes, fixes, and final output.

This is not a generic demo and it is not marketing copy. The goal is to leave behind something another developer can clone, inspect, run, and learn from.

## What This Experiment Tries To Prove

The core thesis is simple:

> HyperFrames should be understandable by building with it.

This project tries to prove that HyperFrames can be used as a practical developer tool for producing a clear video from web-native source files. The intended proof is not just the final MP4. The proof includes the project structure, setup notes, prompts, script, storyboard, commands, errors encountered, and repeatable render path.

## Expected Output

The current main article demo is a 90-second technical developer walkthrough generated from this repository.

The video should explain:

- What HyperFrames is.
- Why using HTML as a video source is useful.
- The basic setup requirements.
- The high-level workflow: initialize, preview, render.
- The final idea: HTML is the source, MP4 is the artifact.

The current final demo has been produced at `renders/final-demo.mp4`.

The earlier v2 walkthrough is preserved at `renders/hyperframes-in-60-seconds.mp4`.

## Tools

Planned tools:

- HyperFrames CLI, pinned as a local npm dependency.
- Node.js 22 or newer for the JavaScript runtime.
- Docker for the default render path.
- FFmpeg 6 or newer for optional host-local rendering.
- GSAP, pinned as a local npm dependency, for timeline animation.
- HyperFrames TTS with Kokoro-82M for AI-generated voiceover.
- Python `.venv` for local TTS dependencies.
- Markdown for documentation, prompts, script, storyboard, and build notes.
- Git for versioned build history.

Validated so far:

- Local Node.js: `v24.11.1`, which satisfies the `>=22` runtime requirement.
- npm package: `hyperframes@0.6.80`.
- Docker CLI: available.
- Docker daemon: available through `docker info`.
- HyperFrames `doctor` detects Docker as running.
- Host FFmpeg: not currently available on PATH.
- TTS Python dependencies: installed in `.venv`.

## How To Run Once Ready

This project is partially implemented. The guide is Docker-first for rendering, and the first Docker render has completed.

Install dependencies:

```bash
npm install
```

Check the local environment:

```bash
npm run doctor
```

Check Docker:

```bash
npm run doctor:docker
```

Preview the composition:

```bash
npm run dev
```

Check the composition:

```bash
npm run check
```

Render the video:

```bash
npm run render
```

Render the final article demo:

```bash
npm run tts:final-demo
npm run final-demo:check
npm run final-demo:render
```

Output path:

```text
renders/final-demo.mp4
```

Generate the AI voiceover:

```bash
npm run tts:setup
npm run tts
```

## Current Project Status

Status: final article demo rendered and verified.

Completed:

- Repository structure created.
- Local npm project created.
- HyperFrames pinned as a local dev dependency.
- GSAP pinned as a local dev dependency.
- First `index.html` HyperFrames composition drafted.
- HyperFrames managed Chrome verified from cache.
- `npm run check` run successfully with 0 lint errors and 0 layout issues.
- `npm run snapshot` captured four verification frames and a contact sheet.
- Docker-first rendering plan documented.
- `npm run render` produced `renders/hyperframes-in-60-seconds.mp4`.
- Rendered MP4 verified with containerized `ffprobe`: 1920x1080, 30fps, 108 seconds, 3240 frames.
- Rendered MP4 contact sheet extracted to `video/hyperframes-in-60-seconds/screenshots/render-contact-sheet.jpg`.
- AI TTS voiceover generated with HyperFrames `tts`, Kokoro-82M, voice `af_nova`.
- Rendered MP4 now includes AAC audio.
- Audio/TTS article notes documented in `docs/006-audio-and-tts-for-the-article.md`.
- Article outline documented in `docs/007-article-outline.md`.
- Video expansion plan documented in `docs/008-video-expansion-plan.md`.
- Reproducible proof captured under `evidence/2026-06-07/`.
- Composition architecture refactored into `index.html`, `compositions/`, and `styles/video.css`.
- HyperFrames validation now reports 0 errors, 0 warnings, and 0 layout issues.
- V2 demo implemented and rendered with Docker.
- HyperFrames capability map drafted in `docs/010-hyperframes-capability-map.md`.
- Capability experiments started in `experiments/`.
- Experiment suite notes documented in `docs/011-experiment-suite.md`.
- Local tooling fixes documented in `docs/012-local-tooling-fixes.md`.
- Captioned main render documented in `docs/013-captioned-main-render.md`.
- Publication checklist documented in `docs/014-publication-checklist.md`.
- Thesis document started.
- Research notes started.
- Setup plan started.
- Prompt briefs started.
- Initial 60-second script drafted.
- Initial storyboard drafted.
- Render notes file created.
- Final demo composition implemented in `video/final-demo/`.
- Final demo TTS voiceover generated at `video/final-demo/assets/audio/final-demo-af-nova.wav`.
- `npm run final-demo:check` completed with 0 errors, 0 warnings, and 0 layout issues.
- `npm run final-demo:render` produced `renders/final-demo.mp4`.
- Final demo FFprobe evidence captured at `video/final-demo/evidence/ffprobe-final-demo.json`.

Pending:

- Keep `npm run doctor:docker` as an explicit Docker preflight for this tutorial.
- Resolve `npm run doctor` host-local FFmpeg/FFprobe warnings only if local rendering is needed.
- Review `renders/final-demo.mp4` end to end for editorial pacing.
- Add burned-in word-level captions to the final demo if the article needs an accessible embed.
- Continue only targeted experiments: Rive or cloud/publish/lambda/auth should wait until assets, accounts, and credentials are explicitly decided.
