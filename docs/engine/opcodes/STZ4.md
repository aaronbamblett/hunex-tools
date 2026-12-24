# STZ4

Scales a sprite slot's image in x and y from an initial zoom to a target zoom, over a duration in milliseconds if one is given. Zoom values are in per-mille. The command sets the scale and carries on: it does not wait. The Steam build has a handler for opcode `0x246` [code]. The two builds store scales differently and resolve omitted values differently (see Differences).

Source spelling: `_STZ4(4,984,984,984,984,0,0,0)`.

## Operands

| Operand | Switch build | Steam build |
|---|---|---|
| 0: slot | Slot 0 to 39, default 0 | Slot 0 to 63 |
| 1: initial x zoom | Default: the saved value at `+0x7d4` | Default `0x80000000` (retain-state sentinel) |
| 2: initial y zoom | Default: the saved value at `+0x824` | Default `0x80000000` |
| 3: target x zoom | Default: the saved value at `+0x7d4`, retained when omitted | Default `0x80000000` |
| 4: target y zoom | Default: the saved value at `+0x824`, retained when omitted | Default `0x80000000` |
| 5: duration | Default 0. Converted to `trunc(60*n/1000)` ticks. | Default 0. Stored raw. |
| 6: [easing number](../easing.md) | Default 0 | Default 0 |
| 7: scale mode | Retained from `+0x874` when absent | Default `0x80000000` |

Operands 1 and 2 are the initial x and y zoom, and operands 3 and 4 the target x and y zoom.

## Using it

Examples: `_STZ4(4,984,984,984,984,0,0,0);` sets slot 4 to zoom 984 in both axes at once. [data] Corpus example: dump/scr0001.txt, statement 65, after STBR (the blend mode) and before SNX4.

Traps:

- [code] A slot outside the range does nothing. On Switch, slots above 39 branch past the setter (`0x62a7c–0x62a80`). On Steam, slots above 63 are skipped (`0x140102772–0x140102776`).
- [code] Switch stores zoom as 16-bit halfwords. Steam stores the scale as a float. Negative scales keep their sign on Switch, because its readers load the halfword with sign extension (`0x34898`, `0x348a0`).
- [knife] An omitted start or target is the zoom the slot last reached, which is the target of an earlier tween even if that tween is still running.
- [code] On Switch, an omitted initial value comes from the saved state, so the start point depends on earlier calls. On Steam an omitted value comes from the pending request or the current scale.
- [code] A duration of 0 is an immediate change. On Steam the sync takes a timed path when the stored duration is above zero (`0x140149e15`, `0x140149ebc`). The unit of that Steam tween is not established.
- [data] Corpus: 32,316 calls. 28,206 give all eight operands, 2,403 omit only operand 7, and 1,707 omit one or more of operands 1 to 4.
- [data] Two corpus calls have a nonzero duration. dump/scr0331.txt statement 1889 uses duration 1000 with selector 3. dump/scr0493.txt statement 10253, `_STZ4(4,-964,964,-964,964,2000,0,0)`, uses duration 2000 with a mirrored scale. Both are converted to ticks as the operand 5 row describes.

## Switch build

[code] T dispatch `0x793d4–0x793dc` calls `0x62a30`. Omitted initial values come from the saved halfwords at `+0x7d4` and `+0x824`. Provided target values replace those saved halfwords, and omitted targets retain them (`0x62ad0–0x62c58`). Operand 5 is converted to ticks (`0x62b44–0x62b6c`). Operand 7 is a scale-mode byte kept from `+0x874` when it is absent (`0x62c6c–0x62ca4`).

[code] The setter at T `0x33210` stores the target scales, mode, counters and deltas into live slot state (`+0x9c`, `+0x9e`, `+0xa2`, progress at `+0x90`, `+0xe4` to `+0xec`). The selector setter at `0x33300` writes `+0xa0` and `+0x8e`. The handler marks the stage dirty and returns 0 (`0x62ca8–0x62cf8`). The dispatcher continues.

[code] The scale changes over later updates. The command does not itself wait or play sound.

[inferred] The visual scaling follows from the stored scales and interpolation deltas (T `0x33210–0x332fc`). STCF (the wait command) mask bit 4 checks `+0x84`, but this setter writes `+0x90`, and the STCF predicate does not inspect `+0x90` directly (`0x33cb0–0x33da0`). A blanket claim that STCF waits for every kind of zoom is not supported.

## Steam build

[code] Opcode `0x246` → S `0x1401026c0`, registered at `0x1401067ce–0x1401067dc`. The eight-field recipe is `_STZ4:0`. The handler converts the scales by dividing by 1000. It resolves omitted values from the pending request or the current scale. It writes the request at `+0x124`, the scales at `+0x12c` to `+0x138`, the mode at `+0x13c`, the duration at `+0x140` and the selector at `+0x144` (`0x1401027c1–0x1401028f3`). It returns 0 (`0x1401028ff`) and is not a barrier.

[code] The sync consumes completed and immediate requests at `0x140149dd3–0x140149f11`. The mode becomes a boolean by comparison with 1.

[data] Mahoyo: 20,257 calls. `raw/1_0.chs@0x598` supplies slot 1, four scale values of 1000 and three zero tail fields, after sprite setup.

## Differences

[code] Switch stores zoom as halfwords and interpolates with tick and short counters. Steam keeps a float scale and a dword duration and selector (T `0x62bf8`, `0x62c2c`, `0x33210`; S `0x1401028af–0x1401028f3`).

[code] An omitted scale mode keeps the stored byte on Switch. On Steam it resolves against the pending or current mode.

[inferred] For calls that omit operands, Switch uses its saved halfwords and Steam uses the pending request or current scale. The two agree only if those values match at the time of the call.

[inferred] Large and negative scales, sub-tick durations, mode flags and interrupted requests are not shown to match between the builds. Neither immediate handler gives a completion guarantee.

## Usage

[data] 32,317 occurrences in total, 4,626 of them early. The most common adjacency is STBR → STZ4 → STCH (3,487 occurrences). Example: dump/scr0001.txt, statement 65. These are static occurrences, not execution counts.

## Unverified

[inferred] The meaning of the scale mode, and whether timing matches between the builds (T `0x33300`; S `0x1401028e5–0x1401028f3`).

[inferred] Record a nonuniform scale tween with omitted endpoints and a sub-frame duration. Interrupt it midway, then compare the per-frame scales and the STCF completion on both builds.
