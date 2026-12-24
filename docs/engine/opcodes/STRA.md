# STRA

Turns a heat-haze distortion on or off for one sprite slot, or for every live slot with slot -1. While it is on, the slot's image wobbles sideways and up and down, the selector picks the ripple pattern, and the duration sets a fade-in time in milliseconds. Steam opcode `0x258` is a stock WoH.exe opcode [code], but its consumer draws a mesh warp rather than Switch's per-pixel displacement, so the Steam effect does not look the same (see Differences).

Source spelling: `_STRA(12,1)`.

## Operands

| Operand | Meaning | Switch default | Allowed values |
|---|---|---|---|
| 0: slot | Sprite slot to affect. -1 means every live slot. | 0 [code] | Switch: -1 to 39. Other values do nothing [code]. Steam: negative for a broadcast, 0 to 63 for one slot. A slot of 64 or more does nothing [code]. |
| 1: selector | Ripple record to use. 0 turns the effect off. | 0 [code] | Switch: 1 to 557 are valid records [code]. The corpus uses 152 distinct records [data]. |
| 2: duration | Fade-in time in milliseconds, or the fade-out time when the selector is 0. 0 means immediate. | 0 [code] | Switch converts it to ticks as `trunc(60 * ms / 1000)` [code]. |

On Steam the handler reads the three operands as given and applies no defaults [code].

## Using it

Examples:

- `_STRA(39,372);` turns on record 372 for slot 39. It stays on until a later call. The corpus uses this form with the duration left at 0 [data].
- `_STRA(26,326,1250);` turns on record 326 for slot 26 with a 1250 ms fade-in [data].
- `_STRA(-1,0,0);` turns the effect off on every live slot.

Traps:

- [code] On Switch, a write reaches only a slot that is live (its state is at least 1). A slot created after the call is not affected.
- [code] A selector of 0 with a duration of 0 turns the slot's haze off at once.
- [data] The duration is a fade-in over that time, not a delay. The strength rises to full over exactly that time.
- [code] On Steam, a negative slot with a positive selector makes no per-slot request. Use slot numbers 0 to 63 with a positive selector on Steam. [inferred] The corpus does use the negative form (`raw/1dot5_3.chs@0x217c`, slot -1, selector 1, duration 0), so its Steam route is not settled.
- [code] On Steam, slots 40 to 63 are accepted. Switch accepts only 0 to 39. The corpus has no call on a slot above 39 [data].
- [data] In the corpus, only selectors 236, 237, 326, 336 and 349 have a nonzero `r9` value (the record's fade-in length).

## Switch build

[code] Dispatch at T `0x78030–0x78038` calls `0x643a0`. The slot defaults to 0. A value of -1 applies to every slot from 0 to 39 that is live. Values -1 to 39 are accepted (`0x64438–0x64444`). The selector and the duration are narrowed to signed halfwords. The command returns 0 and does not wait.

### Slot state and writes

[code] Each slot holds the selector (`+0x238`), a phase (`+0x23a`), a fade-in counter (`+0x23c`), a fade-out duration (`+0x23e`) and a fade-out remaining count (`+0x240`).

[code] The command writes only to slots whose state at `+0x14` is at least 1:

- Immediate enable (selector nonzero, duration 0, `0x645a8`): sets the selector, the phase and the fade-in counter to 0.
- Timed enable (selector nonzero, duration nonzero, `0x64548`): sets only the fade-in counter, to `trunc(60*ms/1000)`.
- Timed disable (selector 0, duration nonzero, `0x64598`): sets the remaining count and the duration as tick counts.
- Immediate disable (selector 0, duration 0, `0x64640`): sets the selector, the phase, the remaining count and the duration to 0.

[code] The selector is also stored in the per-slot halfword array (T `0x64524`, slots 0 to 39), and snapshot restore copies it back into the slot (T `0x5cae0`, `0x7e588`).

### Per-frame update

[code] The update loop at T `0x3e840–0x3e8ec` runs inside the frame function (T `0x3db00`). Each pass adds a delta to the phase of every slot with a positive selector, then wraps it modulo 31416 (`(phase + delta) mod 31416`, magic `0x42c11789`). A fade-in counter is cleared once the phase reaches it. The fade-out remaining count drops by the delta; when it expires, the selector, the fade-out duration and the remaining count are cleared. A selector of 0 or less zeroes the phase.

[code] The delta is stored at `[sp+0x1c]` (`0x3de3c`) as `M * G`. The frame function receives a step count n. M = n when n is below 2, otherwise M = n/2 + 1 (`0x4b4e8–0x4b4ec`). A normal pass has n = 1, so M = 1 and the delta is G. Skip and turbo passes use larger counts (3, 7 and 32).

[code] The frame factor is clamped to 1 to 5 when stored (T `0xccb58–0xccb68`), and the reader at T `0xaead0` caps it at 2, so G is 1 or 2. It is `trunc((trunc(100*us/16683.35) + 77) / 100)`, where `us` is the frame length (constant `0x468256b3`, store at `0xccb70`). [inferred] The unit of `us` is taken to be microseconds: at 60 fps G is 1 and at 30 fps it is 2. On a normal pass the delta is therefore G.

### Envelope

[code] With a nonzero fade-in counter, the envelope is `E = trunc(min(ms, r9) * 1000 / r9)`, where `ms` is the phase converted to milliseconds (`N*1000/60`). E runs from 0 to 1000 (T `0x372cc–0x37318`).

[code] With no fade-in and a fade-out duration of at least 1, E = `trunc(remaining * 1000 / duration)`. Otherwise E = 1000 (T `0x3731c–0x37344`, `0x374dc`).

### Record and shader

[code] Selectors 1 to 557 resolve to ten-float records (T `0x8e990–0x8e9ac`). The draw uses draw kind 38, which runs the haze program. For record fields `r0` to `r9`, phase `N`, render size `W,H`, texture allocation size `Tw,Th` and envelope `E`, the displacement is:

```text
Ax = E * W / 1024000 * r6 * r2
Ay = E * W / 1024000 * r6 * r5
Fx = (r0 + 0.1*r7) * Th / (2*H)
Fy = (r3 + 0.1*r7) * Tw / (2*W)
Px = frac_trunc(r8 * (N/60 + r1) / 3)
Py = frac_trunc(r8 * (N/60 + r4) / 3)
du = Ax/Tw * sin(2*pi * (fract(v*Fx) + fract(Px)))
dv = Ay/Th * cos(2*pi * (fract(v*Fy) + fract(Py)))
output = texture(u+du, v+dv) * RGBA_modulation
```

[code] `frac_trunc(x) = x - trunc(x)`. Output with zero alpha is discarded. Constants 12 to 15 hold `(Tw, Ax, Fx, Px)` and constants 16 to 19 hold `(Th, Ay, Fy, Py)`. At full envelope (E = 1000) the amplitudes in texels are `W * r6 * r2 / 1024` horizontally and `W * r6 * r5 / 1024` vertically.

[code] In the record, `r6` scales both amplitudes, `r2` and `r5` weight the horizontal and vertical axes, `r0`, `r3` and `r7` set the spatial frequency, `r1` and `r4` set the phase offset for each axis, `r8` is the phase speed, and `r9` is the fade-in length in milliseconds. The effect moves the UV sample. It does not blur or filter the image.

[data] Worked records: selector 320 is `(1,1,1,0,0,0,7,10,1,0)`, a horizontal wobble of 8.75 texels at W = 1280 with no vertical part. Record 372 is `(1,1,1,0,0,0,10,5,1,0)`, a horizontal shear of 12.5 texels at W = 1280.

### Blend and composite

[code] Switch draws the haze into an offscreen target and then applies the slot's STEC colour grade and opacity. It composites that target with the slot's own blend program (T `0x3825c`, `0x38460`, `0x387cc–0x387fc`): `D' = tex.rgb*tex.a*K * tex.a*O + D*(1 - tex.a*O)`, where K is the modulation colour and O the opacity. A slot whose draw kind is 7 (a blend program) goes through the same target; other kinds are drawn directly.

[inferred] The offscreen target is cleared to transparent black before the haze pass. The clear was not traced.

## Steam build

[code] Opcode `0x258` maps to S `0x140103150`. The handler pops three operands in this order: slot, selector, duration. It returns zero, so the script goes on, and it does not wait (`0x14010394d`).

[code] A slot of 0 to 63 writes one request for that slot. A slot of 64 or more is ignored (`0x14010390c`, `0x140103910`). The request is held in the slot's record at `+0x168` (request flag), `+0x16c` (disable flag, set when the selector is 0 or less), `+0x170` (selector) and `+0x174` (duration).

[code] A negative slot takes a separate path. It records the broadcast state in the context (`0x1401031a2–0x1401031e1`). If the selector is positive, it returns there, so no per-slot request is made. It writes the context fields `+0x70`, `+0x74`, `+0x94`, `+0x98`, `+0x9c` and `+0xa0` first [code]. [inferred] Those fields form a stage-wide request whose consumer is not traced. If the selector is 0 or less, it writes a request with the disable flag set to every slot from 0 to 63, with that selector and duration (`0x140103210`, `0x1401038e7`).

[code] A request is consumed at S `0x14014b343–0x14014b397`, which creates a type-2 effect through `0x140141c60` with callback `0x140141e80`. The callback accepts table IDs 1 to 51 (`0x14020d790 + selector*40`). Selector 320 fails the bound check at `0x140141f09` and installs no native effect.

[code] The Steam consumer rescales the record fields (`r6 × 1.875`, `r7 ÷ 5`, `r9 × 12/16.666666`) and draws subdivided geometry with sinusoidal vertex displacement (S `0x1400780d0`). It does not do Switch's per-pixel UV displacement.

[code] Steam's fixed-function blend colour comes from the packed texture factor, set by the helper at S `0x14008a1b0`. Modes 0 and 32 replace it with white and its byte as alpha. Other modes use it as the packed ARGB texture factor. Every script mode except 0 and 3 has its own blend shader (table `0x596b40`).

[data] None of the 152 Switch records used in the corpus exactly matches a Steam record. [inferred] A shared selector number does not establish a matching effect, because the mesh, formula and timing also differ.

## Differences

[code] Switch gates live writes on slot state and accepts a -1 broadcast over 40 slots. Steam keeps requests for 64 slots. On Steam a negative slot with a positive selector makes no per-slot request.

[code] Switch draws the haze as per-pixel UV displacement. Steam draws subdivided geometry, so the two builds differ in shape.

[code] Switch applies the slot's STEC colour and opacity after the haze pass. Steam's fixed-function path applies the packed texture factor (see Steam build).

[data] About 363 `_STRA` uses sit on slots whose blend is one of 21 nonzero modes, against 206 on mode 0.

[code] Pacing: Switch advances the phase by M times G each pass (see Per-frame update), so the phase rate follows the frame rate. [inferred] At 60 fps and 30 fps this gives 60 steps per second of elapsed time. Above 60 fps the rate is not settled (see Unverified).

## Usage

[data] 569 calls in the corpus, 127 of them in the early scenes. 521 positive selectors collapse to 152 distinct records, and selector 0 occurs 41 times. The common pattern is `_STMA` then `_STRA` then `_STCH` (105 occurrences). Examples: dump/scr0001.txt carries `_STRA(12,1)`, dump/scr0438.txt carries `_STRA(39,372)`, and dump/scr0443.txt carries `_STRA(28,392)` and `_STRA(29,393)`.

[data] Mahoyo: 54 occurrences.

## Unverified

[inferred] A timed enable writes only the fade-in counter on a live slot (`0x64548`), yet the haze must reach the draw. The route that installs the selector for a timed enable was not traced.

[inferred] Above 60 fps, G stays at 1, so the Switch phase advances one step per frame: 144 steps a second at 144 fps. A Switch capture at 144 fps would settle whether the haze runs faster there.

[inferred] A timed enable on a slot that already holds a haze record has not been checked on Switch. Example: `_STRA(8,323)` followed by `_STRA(8,336,650)`.

[inferred] The Steam effect has not been compared with Switch frames for amplitude and frequency, and the save and load behaviour on Steam has not been compared with Switch.
