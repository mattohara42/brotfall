# Brotfall

Endless flowing fractals with music to match. The colours pour inward forever, like a zoom that never ends.

Brotfall is a browser toy inspired by MandleAcid (1993) and the Mac fractal shareware of its day. It is plain HTML and JavaScript with WebGL, and has no build step.

## Using it

The dock at the bottom does the main things: play or pause, reverse, change colours and change fractal. **More** holds presets, music (acid house, downtempo, ambient, plus rain, waves or a stream underneath), Learn, Fly in, Tour and Save picture. **All settings** holds everything else, including how strongly the picture pulses with the music and a soft-edges option.

There are sixteen fractals: Mandelbrot, Julia, four Lambda maps, two distorted Mandelbrots, Biomorph, Newton, Lyapunov, Burning Ship, Tricorn, Celtic, Buffalo and the Sierpinski triangle. The Sierpinski triangle zooms forever: it repeats exactly, so whenever the view gets small it is stepped back up to the same picture at a larger size, with the colours carried over.

Add `#kiosk` to the address for a wall display or screensaver. It starts with the controls hidden and the Tour running. The Tour flies slowly into each place and moves on every 40 seconds, or sooner if the view goes blank. Within one fractal it travels in an arc, out and back in; when the fractal or the blend changes, one picture dissolves into the next. Colours cross-fade at every stop, the fractal changes every third stop, two stops in every four blend in a second view, and a caption names each place. For music, use `#kiosk=acid`, `#kiosk=downtempo` or `#kiosk=ambient`. Add a background sound with a plus, as in `#kiosk=ambient+rain`, or use `#kiosk=waves` alone. Some browsers hold the sound until the first tap or key press. On a Pi, launch Chromium with `--autoplay-policy=no-user-gesture-required` to skip that.

## How it stays light

The fractal is calculated into a stored image only when the view changes. Each frame after that only recolours the stored image, which is the same palette-cycling trick the 1993 original used. Automatic quality lowers the resolution on slow hardware such as a Raspberry Pi 3B+.

While the view moves on a device that can't redraw everything each frame, Brotfall reuses the previous frame: every pixel is copied from where that spot was a moment ago, and a rotating set of 8-pixel tiles is recomputed fresh (in a Bayer order, so each frame's tiles land far from the last frame's), along with anything newly revealed at the edges. Whole tiles keep neighbouring pixels on the same path through the shader, which is what graphics chips need to run fast. When the view stops, one full sharp pass runs.

## Deep zoom

The Mandelbrot set, Julia sets, Distort, Distort II, the Burning Ship, the Tricorn, Celtic and Buffalo zoom to about 10^60× using perturbation. One reference orbit at the centre is computed exactly in JavaScript with BigInt fixed-point maths, then packed into an ordinary RGBA texture (four bytes per float, so no float-texture support is needed). Each pixel tracks only its small difference from that orbit in 32-bit floats on the GPU, and rebases to the start of the orbit whenever its own orbit gets closer to zero than the difference. Pixels inside a minibrot stop early once the orbit's derivative shrinks towards zero. Past 10^27× the differences get smaller than the smallest 32-bit float, so a second build of the shader gives each pixel its own power-of-two exponent, and the iteration-skipping tables store their matrices and radii with exponents too. The view centre is kept in 256-bit fixed point so panning stays exact at any depth.

The Tricorn mirrors each step, so its difference step is the Mandelbrot one with the imaginary part flipped. The Burning Ship, Celtic and Buffalo fold with absolute values; their difference steps use diffabs (|c+d|−|c| worked out by cases), so no two nearly equal numbers are ever subtracted. Julia sets start each pixel from its own point rather than from 0, so they carry a second reference, the critical orbit from 0, and rebase onto that one. Each was checked pixel by pixel against exact BigInt maths at 10^-6 to 10^-25. Parts of the Burning Ship are chaotic enough that even 220-bit and 440-bit exact maths disagree with each other there; those areas look like noise at any precision.

Deep views also skip iterations with bilinear approximation. While a pixel's difference from the reference is tiny, each step is linear, dz' = A·dz + B·dc, with A and B real 2×2 matrices (real rather than complex so the Tricorn's mirror and the folds fit too). Steps merge pairwise into skips of 2 to 4,096 iterations, each with a radius below which it stays accurate; fold radii also stop a skip crossing a fold line. The shader checks the shortest skip first (one lookup), binary-searches longer ones only if that passes, backs off after misses, and gives up on pixels in chaotic dust where nothing ever skips. Sizes of tiny vectors are taken from their largest component, never by squaring, because squares below 1e-38 flush to zero on graphics chips. Measured on an emulated chip: Mandelbrot, Tricorn and Celtic deep views 11 to 12 times faster at 1e-25, others up to 1.7 times, and within noise of the old speed in the worst case. That headroom pays for higher iteration limits in deep views: up to 8,000 (Sharp quality) or 6,000 (Auto, scaled down on slow hardware), with reference orbits up to 12,000 steps.

The other fractals still stop at about 100,000×. Without highp shader floats, or if the deep shader fails to compile, every fractal falls back to the same limit.

## Running locally

```
python3 -m http.server 8080
```

Then open http://localhost:8080. Opening the file directly will not load the 303 voice.

## Credits

The 303 voice (`voice303.js`) comes from SQUELCH under the MIT License. See the notice at the top of that file.
