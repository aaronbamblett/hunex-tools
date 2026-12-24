# FLOP

FLOP starts a falling-sprite overlay whose kind its one operand picks: the value 5 gives one look and any other value gives another. Scripts use it for falling debris in a scene. The statement does not wait.

Source spelling: `_FLOP(5);`.

## Operand

One integer. The value 5 selects one kind of overlay. Any other value, including a missing operand, selects the other kind. Only the value 5 is tested, so a value such as 10 behaves the same as no operand. [code]

## Switch build

[code] The Mahoyo Switch build dispatches FLOP at W `0x58674` (the code is `LOP`, constant `0x4c4f50`) and reaches the helper at W `0x6e7c0`. That helper reads the operand with a default of 0. A value of 5 starts effect 2, and any other value starts effect 3. Both start at once, with zero frames, and the helper returns zero, so the script does not wait.

[knife] Knife gives the same mapping: 5 gives effect 2 and any other value gives effect 3.

[data] Tsukihime's Switch build dispatches the command (T `cmp 0x77d00`), but no Tsukihime script calls it.

## Steam build

[code] Opcode `0x391` (recipe `_FLOP:source`, one integer operand, call 913). The handler is at S `0x140106570`. It pops the operand and stores kind 1 when it is 5 and kind 2 otherwise, at `+0xe0`. It also sets `+0xd8` to 1, `+0xdc` to 1 and `+0xe4` to 0, returns 0, and creates no wait.

## Differences

[code] The Steam kinds are one lower than the Switch effects: operand 5 gives Steam kind 1 and Switch effect 2, and any other value gives kind 2 and effect 3. The same operand test is applied on both builds.

## Usage

[data] 2 calls in the Mahoyo corpus, `_FLOP(5);` and `_FLOP(10);`. These are static counts, not execution counts.

## Unverified

[inferred] The look of each of the two kinds has not been seen in a capture.
