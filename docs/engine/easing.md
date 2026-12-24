# Easing curves

Moves, fades, zooms, rotations and keyframe animations all take an easing number. It sets how the change is spread over its duration: at an even pace, starting slowly, ending slowly, overshooting or bouncing. The Switch and Steam builds use the same numbers for the same curves, so an easing number can be copied from one build to the other.

[code] Each build has one curve function: T `0x31d40` and S `0x140084d90`. The table comes from running both functions on eight points per number and matching the results to the standard formulas. Every number from 0 to 41 gives the same curve on both builds.

## The numbers

| Curve | Slow start (in) | Slow end (out) | Slow start and end (in-out) | Slow middle (out-in) |
|---|---|---|---|---|
| Quadratic | 2 | 3 | 4 | 5 |
| Cubic | 6 | 7 | 8 | 9 |
| Quartic | 10 | 11 | 12 | 13 |
| Quintic | 14 | 15 | 16 | 17 |
| Sine | 18 | 19 | 20 | 21 |
| Circular | 22 | 23 | 24 | 25 |
| Exponential | 26 | 27 | 28 | 29 |
| Elastic | 30 | 31 | 32 | 33 |
| Back (overshoots) | 34 | 35 | 36 | 37 |
| Bounce | 38 | 39 | 40 | 41 |

- 0 and 1 are linear: the change runs at an even pace.
- A number above 41 is linear on Switch. On Steam it is linear too, up to the 71 tested, except 70, which overshoots.
- The names follow the usual easing functions found in animation libraries. "In" for the elastic, back and bounce rows means the effect happens at the start, and "out" that it happens at the end.

## Where the number goes

| Command | Operand |
|---|---|
| [STCL](opcodes/STCL.md) (position) | 7 in the absolute form, 5 in the relative form |
| [STGS](opcodes/STGS.md) (opacity) | 4 |
| [STZ4](opcodes/STZ4.md) (zoom) | 6 |
| [STRT](opcodes/STRT.md) (rotation) | 4 |
| [STMA](opcodes/STMA.md) (keyframe animation) | field 1 of each keyframe |

Example: `_STGS(0,0,255,500,3);` fades slot 0 in over half a second, quickly at first and then more gently.

[code] On Steam the tween code has two extra values that no script number reaches in stock files: `0x10000` holds for the first half of the duration and then runs at double speed, and `0x10001` finishes in the first half (S `0x1400913a0`). The message window uses them when it opens and closes.

## Open questions

- [inferred] What number 70 is for on Steam.
