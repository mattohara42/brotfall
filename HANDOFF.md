## Status

| | |
|---|---|
| **State** | active |
| **Updated** | 2026-12-15 |
| **Last change** | Filaments mode no longer blacks out the screen when a dive on Burning Ship, Distort or the other non-Mandelbrot deep fractals switches to deep drawing (PR #5, merged). The smarter reference choice was measured and dropped. |
| **Blocked on Matt** | Watch a long Sierpinski fly-in and say if the colour dissolve every 24 levels is noticeable. Try a fly-in past 10^-30 on the phone and the Pi 3B+, including on Distort. Earlier asks still open: rain and waves on real speakers, "Sharp while moving" on and off. |
| **Next** | Nothing queued. Filaments now match across the deep switch: the deep shader draws them only for Mandelbrot and Julia, as the normal one always did. Real filament outlines for the other six deep fractals would need dust handling first (on Burning Ship and Distort the outline test blacked out 99 to 100% of the screen). |
| **Links** | https://brotfall.netlify.app and https://claude.ai/artifact/Qcb1hwkMgX5MnMd7wTPo2P |

## How the project is shipped

- Everything is one file, `index.html`, plus `voice303.js` (the 303 AudioWorklet), `icon.svg` and `manifest.webmanifest`.
- Pushing to `main` deploys to Netlify automatically (repo linked to the `brotfall` site, no build step, publish dir is the root).
- The claude.ai artifact is a public copy. Republish `index.html` to it after each push. It declares the `downloads` capability so Save picture works there.

## Where things are in index.html

- Compute shader `FS`: `esc()` for normal precision, `escDeep()` (under `#define DEEP`) for perturbation. Colour pass `DFS` recolours the cached escape values every frame.
- Extra-deep zoom: `prDeepX` is the same shader built with `#define FEXP` (constant `FX`), used below `FEXP_AT` (1e-27). Each pixel's difference is `w·2^E`; `E` is 0 while plain floats suffice. Skip tables store A and B as mantissa matrices plus exponents and the radius as log2, 11 texels per entry. The 256-bit centre still has about 57 spare bits at 1e-60; going deeper means raising `PBN`, which changes the `hc` numbers in saved views and links.
- Deep zoom: `HC` is the view centre in 256-bit BigInt fixed point. `ensureRef()` builds the reference orbit (and the critical orbit for Julia) and packs floats into an RGBA8 texture. `buildBLA()` builds the skip tables. Deep fractals are in `DEEPF`. Distort (6) scales the imaginary part of each step by `p[0]`. Distort II (7) starts at (cx, 0), so like Julia it stores a second reference orbit from 0 and switches to it on rebase (`two` in the shader).
- Motion: pixel reuse (`rpPrev`, tiles in Bayer order), automatic quality (`rs`, `mf`, `cs`), dissolves (`xTex`), palette crossfades (`palStep`).
- Acid music: `newRiff()` builds the 16-step bassline `pat` (slides carry a glide time `gl`, passed to `voice303.js` as `glide`) and the riff's `drums`. `play()` sequences both; the percussion line plays in bars 4 to 7 of every 8, and bar 3 of every 4 ends in a fill.
- Endless Sierpinski: `sierWrap()` runs every frame. Below S.s 0.004 it finds how many doubling steps the whole window (with margin) shares, applies them as one affine map to the centre, the fly-in target and the reused pixels, and adds the steps to `S.sk`, which `esc()` adds to the escape count (`skA`). `S.skAll` keeps the total for the zoom readout. Every 24 steps `S.sk` drops by 24 under a dissolve, because log palettes lose contrast at large counts. A window that straddles an edge between two parts can't step, so the fly-in aims at `sierAim()`, a gasket point that never sits on an edge; manual zooming on an edge still stops at the old floor. After a step, float32 rounding makes about 2% of pixels (sub-pixel detail) differ slightly; the new frame is the more accurate one.
- Stream background (in `startBg()`): a low noise bed, a faint high spray, and sine bubbles whose pitch rises as they fade. About 4 a second (`busy*.45` chance per 60 ms tick), 300 Hz to 1.2 kHz. Matt found 80 and then 20 a second too busy.
- Tour and kiosk: `tourStep()`, `#kiosk=ambient+rain` style hashes.

## Lessons from this round (read before changing the shader or startup)

- **Declaration order.** Three times a `let`/`const` was declared below the startup code that first uses it (`RP`, `blaTex`/`BLA`). Graphics then fail at load, sometimes silently. Declare graphics state near `let rTex=...`, above `initGL()`. Every test run should confirm `glOK` and `prDeep`.
- **Never square tiny vectors in the shader.** Below about 1e-19, `dot(v,v)` flushes to zero on GPUs. Use `mx(v)` (largest component) or rescale first.
- **Test spots matter.** Bisect for edge points with an escape limit near 300, not 3000, or every view is "not yet escaped". Avoid fold lines (x² = y²) for Celtic and Buffalo. Parts of Burning Ship and Buffalo are chaotic dust where 220-bit and 440-bit exact maths disagree; check stability before trusting a mismatch. The antenna tip near -2 is a stable spot for both.
- **Testing method.** Headless Chromium with SwiftShader. Inject a `window.__t` hook into a copy of `index.html`, compare `escDeep` probe output with BigInt maths per pixel, and pause the frame loop for timing. SwiftShader is slow, so screenshots of heavy deep views can time out.

- **Extra-deep test spots.** The -2 antenna tip gives varied counts at any depth for all eight deep fractals (Distort and Distort II keep the real axis real). Distort with p[0] = 0.7 is more sensitive there than the Mandelbrot set: some pixels move 3 counts under a one-in-10^7 nudge. A period-1897 minibrot found by ball-period plus Newton from the seahorse spot (about 1e-39 across) exercises rebasing and the inside test. Bisected points give flat counts at depth, so they only catch gross errors. Celtic and Buffalo pixels that disagree by a few counts are usually ones that move that much when their position shifts by one part in 10^7.
- **Deep speed is set by the pixels, not the reference (measured December 2026).** On a Mandelbrot fly-in from 1e-14 to 1e-36 the centre's orbit escapes after 100 to 500 iterations and the deepest pixel lasts about twice as long. Moving the reference to that deepest pixel changed frame time by a few percent either way, with skip tables on or off, because rebasing already carries pixels past a short reference. A minibrot nucleus as reference (orbit never escapes) was 35 to 45% slower. The skip tables do their job: a typical pixel skips the first half of its iterations in about 11 jumps, then single-steps the rest because its difference has outgrown even a one-step skip's radius. Loosening the radius constant (e in `blaStep`) 16-fold halved one view's time but added wrong pixels in others, so it stays at 2.4e-7.

## Ideas not done yet

- Past 10^-60: raise `PBN` with a conversion for old saved `hc` values.
- Read the reference orbit from a float texture where the chip supports one, keeping RGBA8 as the fallback, to cut the decode cost of every single step. Unproven: time a throwaway version on real hardware first, because SwiftShader timings say little about texture decode cost.
