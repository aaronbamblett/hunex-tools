# XSKR

XSKR lets a held controller button skip the staff roll: holding a button for 3 seconds jumps to the label you give, while a bar fills on screen. Scripts set it before the staff roll and clear it with a negative first operand. The statement does not wait.

Source spelling: `_XSKR(127,ROLL_SKIP);` and `_XSKR(-1,);`.

## Operands

| Position | Meaning | Unit or values | Default |
|---|---|---|---|
| 0 | Mode | 0 or more turns the skip on; a negative value turns it off [knife] | -1 (off) [knife] |
| 1 | Label | the label to jump to when the skip completes [knife] | none |

## Using it

Example: `_XSKR(127,ROLL_SKIP);` turns the skip on, with the jump going to label `ROLL_SKIP`. `_XSKR(-1,);` turns it off.

Traps:

- [knife] On Switch, either form restarts the hold count, so a held button does not carry over from before the call.
- [knife] On Switch, a negative first operand does nothing, even if a label is given.

## Switch build

[code] The Mahoyo Switch build dispatches XSKR at W `0x57d90` (the code is `SKR`, constant `0x534b52`, with `b.ne` to `0x57d94` for other codes). The body at W `0x57d98` calls the operand helpers at `0x7dd4`, `0x7ef0` and `0x7ff4`.

[knife] Knife stores the first operand as the mode, and stores the label only when the mode is 0 or more. It also resets the hold count. While the skip is set, a held button fills a bar on a 3 second hold.

[data] Tsukihime's Switch build has no dispatch for the code and no uses.

## Steam build

[code] Opcode `0x122` (recipes `_XSKR:label` and `_XSKR:empty`, both two operands, call 290). The handler is at S `0x140109890`.

[code] The handler pops two values. It sets a flag at `+0x388` of the engine state to 1 on every call.

[code] A first value of 0 or more stores 1 at `+0x38c` and stores the second value at `+0x390`, then returns 0. A negative first value writes a different eight-byte value to `+0x38c` and returns 0. Neither path creates a wait.

## Differences

[code] Both builds take the same two operands and do not wait. The Steam handler sets a flag and stores the label value, but the 3 second hold and the bar are not in this handler.

## Usage

[data] 4 calls in the Mahoyo corpus: `_XSKR(-1,);` twice, `_XSKR(127,ROLL_SKIP);`, and one call with `ROLL_SKIP_WIK`. These are static counts, not execution counts.

## Unverified

[inferred] Whether the Steam build runs the 3 second hold and the bar, which must be in code that reads the flags at `+0x388` and `+0x38c`. Also what the negative path writes to `+0x38c`.
