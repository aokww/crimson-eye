# ASCII Eye

Single-file HTML canvas animation: a bloodshot eye rendered entirely in ASCII.
Open `ascii-eye-2.html` in a browser. No dependencies, no build.

## Demo

![demo](wp.gif)

## Interaction

- **Move pointer** — eye and pupil track the cursor.
- **Click / tap** — blink + particle burst + blood spatter.
- **Idle ~4.5 s** — eye wanders on its own, auto-blinks continue.

## How it works

- **Grid** — viewport split into `8×13 px` cells; one glyph per cell from ` .:-=+*#%@`.
- **Lid** — per-column ellipse, animated on blink (auto every 3–7.5 s, plus on click).
- **Gaze** — `ix, iy` ease toward pointer (or Lissajous wander when idle) + random saccades.
- **Iris/pupil** — radial fibers, ring highlight, limb darkening, dilation, heartbeat pulse.
- **Blood** — per-cell `stain` buffer; deposits drip down rows and decay. Glyphs from `.:;oO0#%@`.
- **Particles** — radial burst with gravity; on death they splat into `stain`.
- **Post** — red glow, flash, shake, boost; all decay exponentially.
- **Background** — sparse drifting glyphs from `seed` + proximity to cursor.

## Tunables

```js
const CW = 8, CH = 13;       // cell size, px
const RAMP = ' .:-=+*#%@';   // shading glyphs
const BL   = '.:;oO0#%@';    // blood glyphs
```

Also: `nextAuto` (blink cadence), `nextSac` (saccade cadence), `pr` (pupil radius),
and decay constants in `boost *=`, `flash *=`, `shake *=`, `dil *=`.

## Notes

- Adapts to `resize`; respects `devicePixelRatio`.
- Frame-rate independent via `dt`; `requestAnimationFrame` loop.
