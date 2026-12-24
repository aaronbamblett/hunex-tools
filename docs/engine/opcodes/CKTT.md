# CKTT

CKTT turns the hands of a CKDP clock to a new time over 18 frames, in a straight line. Scripts use it to advance a clock in the middle of a scene. The statement does not wait, so the script goes on while the hands are still moving.

Source spelling: `_CKTT(9,9,49);`.

## Operands

| Position | Meaning | Unit or values | Default |
|---|---|---|---|
| 0 | Layer | the first layer of a clock made by CKDP; 0 to 34 on Switch [knife]; 0 to 58 on Steam [code] | 0 |
| 1 | Hour | hour to turn the hour hand to [inferred] | 0 |
| 2 | Minute | minute to turn the minute hand to [inferred] | 0 |

## Using it

Example: `_CKTT(9,9,49);` turns the clock on layers 9 to 13 to 9:49.

Traps:

- [knife] CKTT moves the hands of a clock that already exists. It does not create one, so run CKDP first.
- [knife] On Switch the move takes 18 frames, linear.
- [code] On Steam a layer above 58 leaves the handler at once.

## Switch build

[code] The Mahoyo Switch build dispatches CKTT at W `0x576cc` (the code is `KTT`, constant `0x4b5454`) and calls the handler at W `0x7bb0`. Operand 0 defaults to 0. The handler calls three helpers that are not traced on this page.

[data] Tsukihime's Switch build has no dispatch for the code and no uses.

## Steam build

[code] Opcode `0x381` (recipe `_CKTT:source`, three integer operands, call 897). The handler is at S `0x1401063e0`.

[code] The recipe pushes the operands in the order 2, 1, 0, so the handler pops the layer first. It compares the layer with 58 and returns 0 at once if it is higher. Otherwise it works out a target angle for each hand from the hour and minute, then calls an engine helper four times to start the moves [inferred].

## Differences

[knife] Switch moves the hands over 18 frames, linear. The Steam move length is not settled by the reading.

## Usage

[knife] Knife's command table records 12 uses in the Witch corpus. This is a static count, not an execution count.

## Unverified

[inferred] The Steam move length and easing, and whether the Steam hands take the same 18 frames as the Switch build.
