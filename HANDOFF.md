## Status

| | |
|---|---|
| **State** | active |
| **Updated** | 2026-12-13 |
| **Last change** | Deep views skip iterations (bilinear approximation) and allow up to 8,000 iterations. |
| **Blocked on Matt** | Try a long Fly in on a phone and on the Pi 3B+ and report smoothness. Say whether the rain, waves and stream sound right on real speakers. Compare "Sharp while moving" on and off on the phone. |
| **Next** | Give each pixel its own exponent so deep zoom goes past 10^30. |
| **Links** | https://brotfall.netlify.app and https://claude.ai/artifact/Qcb1hwkMgX5MnMd7wTPo2P |

## How the project is shipped

- Everything is one file, `index.html`, plus `voice303.js` (the 303 AudioWorklet), `icon.svg` and `manifest.webmanifest`.
- Pushing to `main` deploys to Netlify automatically (repo linked to the `brotfall` site, no build step, publish dir is the root).
- The claude.ai artifact is a public copy. Republish `index.html` to it after each push. It declares the `downloads` capability so Save picture works there.

## Where things are in index.html

- Compute shader `FS`: `esc()` for normal precision, `escDeep()` (under `#define DEEP`) for perturbation. Colour pass `DFS` recolours the cached escape values every frame.
- Deep zoom: `HC` is the view centre in 256-bit BigInt fixed point. `ensureRef()` builds the reference orbit (and the critical orbit for Julia) and packs floats into an RGBA8 texture. `buildBLA()` builds the skip tables. Deep fractals are in `DEEPF`.
- Motion: pixel reuse (`rpPrev`, tiles in Bayer order), automatic quality (`rs`, `mf`, `cs`), dissolves (`xTex`), palette crossfades (`palStep`).
- Tour and kiosk: `tourStep()`, `#kiosk=ambient+rain` style hashes.

## Lessons from this round (read before changing the shader or startup)

- **Declaration order.** Three times a `let`/`const` was declared below the startup code that first uses it (`RP`, `blaTex`/`BLA`). Graphics then fail at load, sometimes silently. Declare graphics state near `let rTex=...`, above `initGL()`. Every test run should confirm `glOK` and `prDeep`.
- **Never square tiny vectors in the shader.** Below about 1e-19, `dot(v,v)` flushes to zero on GPUs. Use `mx(v)` (largest component) or rescale first.
- **Test spots matter.** Bisect for edge points with an escape limit near 300, not 3000, or every view is "not yet escaped". Avoid fold lines (x² = y²) for Celtic and Buffalo. Parts of Burning Ship and Buffalo are chaotic dust where 220-bit and 440-bit exact maths disagree; check stability before trusting a mismatch. The antenna tip near -2 is a stable spot for both.
- **Testing method.** Headless Chromium with SwiftShader. Inject a `window.__t` hook into a copy of `index.html`, compare `escDeep` probe output with BigInt maths per pixel, and pause the frame loop for timing. SwiftShader is slow, so screenshots of heavy deep views can time out.

## Ideas not done yet

- Per-pixel exponent (floatexp) to pass 10^30, then raise `DEEP_FLOOR`.
- Deep zoom for the two distorted Mandelbrots.
- Endless Sierpinski zoom using its exact self-similarity.
- Smarter reference choice (longest-lived point in view) for faster rendering.
