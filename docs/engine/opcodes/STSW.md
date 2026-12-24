# STSW

STSW makes one stage layer sway: it drifts side to side and up and down until STQS stops it. Scripts use it for a figure or background that should float. The statement does not wait.

Source spelling: `_STSW(18);`.

## Operand

One integer: the layer to sway. The default is 0 [knife]. The corpus uses one call, `_STSW(18);`. [data]

## Using it

Example: `_STSW(18);` starts layer 18 swaying. It keeps going until `_STQS(18);` (or a negative `_STQS`) stops it.

Traps:

- [knife] STSW has no duration. Only STQS stops the sway.
- [knife] On Switch the sway is a random motion per axis. Each axis picks a period of 60 to 119 frames and an amplitude of 5 to 9 units, and the offset follows the sine of the phase on some frames only.

## Switch build

[code] The Mahoyo Switch build dispatches STSW at W `0x599a0` (the code is `TSW`, constant `0x545357`) and branches to `0x599a8`, which calls the handler at W `0x6e5c0`. That handler first builds the operand list (W `0x7dd4`). The rest of the effect is not covered by this page.

[knife] Knife sets the layer's sway as a type 1 quake with a period of 1 and no time limit.

[data] Tsukihime's Switch build has no dispatch for the code and no uses.

## Steam build

[code] Opcode `0x274` (recipe `_STSW:source`, one integer operand, call 628). The handler is at S `0x140104520`.

[code] The handler pops the layer. A layer of 64 or more leaves the handler at once, returning 0. Otherwise it finds that layer's record in the layer table that STQS also uses (records 0x220 bytes long, from the table base at engine state `+0x288`), and sets these fields:

- dword at `+0` to 1;
- qword at `+0x1a0` to 1;
- qword at `+0x1a8` to -1;
- dword at `+0x1b0` to 0;
- dword at `+0x1b4` to -1;
- dword at `+0x1bc` to 0;
- dword at `+0x1c0` to 5.

[code] It returns 0 and creates no wait. The values at `+0x1a8`, `+0x1b0`, `+0x1b4`, `+0x1bc` and `+0x1c0` are what a period, amplitude, lifetime, delay and mode would look like, but the labels are [inferred].

## Differences

[knife] Knife's sway is type 1, with no time limit. The Steam handler sets a mode of 5 at `+0x1c0`, so the sway curve is not confirmed to match the Switch build.

## Usage

[data] 1 call in the Mahoyo corpus, `_STSW(18);`. This is a static count, not an execution count.

## Unverified

[inferred] The meaning of each Steam field, and whether the Steam sway matches the Switch sway. The field labels above are a guess from their values. The W helper at `0x6e5c0` is covered only to its operand setup.
