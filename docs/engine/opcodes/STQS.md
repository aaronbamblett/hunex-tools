# STQS

STQS stops the shake on one stage layer, or on every layer when given a negative operand. Scripts use it to end a sway or tremor. The statement does not wait.

Source spelling: `_STQS(-1);`.

## Operand

One integer: the layer to stop. A negative value means every layer. The Mahoyo corpus uses the negative form almost always. [data]

## Using it

Example: `_STQS(-1);` stops the shakes on all layers. `_STQS(4);` stops only layer 4.

Traps:

- [code] The statement does not wait, so the next statement runs while the shake stops.
- [knife] A layer above 39 does nothing. Knife keeps the stop for layers 0 to 39.
- [inferred] Whether a negative value also stops the screen shake on the Switch build is not settled. See Unverified.

## Switch build

[code] The Mahoyo Switch build dispatches STQS at W `0x5a4fc` (`b.ne` to `0x57508` for other codes). The handler at W `0x442a0` reads the operand with the shared operand reader (W `0x7dd4`) and then runs its stop path. The helper reads the rest of its state through a global at W `0x320`, which this page does not decode.

[knife] Knife zeroes the layer's shake state but keeps its type. A negative value does this for every layer and stops the screen shake too.

[data] Tsukihime's Switch build has no uses of the command and no dispatch for it.

## Steam build

[code] Opcode `0x272` (recipe `_STQS:0`, one integer operand, call 626). The handler is at S `0x140103e60`.

[code] The handler pops the operand. A non-negative value goes to a per-layer branch at S `0x1401044e1`. A negative value sets the global shake flags at `+0x70`, `+0x74`, `+0xa8` and `+0xac` of the engine state to 1, then loops over the layer table. The table has records 0x220 bytes long, from its base at `+0x288` up to the end at `+0x290`. The handler returns 0 and creates no wait [inferred].

## Differences

[code] Both builds take one operand and do not wait. The negative form is the common one on both builds, and the Steam handler has a separate path for it.

## Usage

[data] 295 uses in the Mahoyo corpus, 293 of them `_STQS(-N);`. These are static counts, not execution counts.

## Unverified

[inferred] Whether the Switch build's negative form also stops the screen shake. Knife says it does. The Steam negative path sets the same flags that SHOK uses for the screen shake, which points the same way, but the effect on screen is not confirmed.
