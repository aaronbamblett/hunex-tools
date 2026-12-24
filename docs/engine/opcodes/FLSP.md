# FLSP

FLSP stops the falling-sprite overlay that FLNT or FLOP started. The sprites fade out over 48 frames on Switch and over 800 ms on Steam. Scripts use it when the falling debris should end. The statement takes no operands and does not wait.

Source spelling: `_FLSP();`.

## Switch build

[code] The Mahoyo Switch build dispatches FLSP at W `0x58684` (the code is `LSP`, constant `0x4c5350`) and calls the handler at W `0x6e860`. That handler passes effect 0 and 48 frames to the shared overlay helper, so the overlay fades out over 48 frames. It returns zero, so the script does not wait.

[knife] Knife gives the same result: the stop runs over 48 frames.

[data] Tsukihime's Switch build dispatches the command (T `cmp 0x77d10`), but no Tsukihime script calls it.

## Steam build

[code] Opcode `0x392` (recipe `_FLSP:source`, no operands, call 914). The handler is at S `0x1401065d0`. It sets `+0xd8` to 1, `+0xdc` to 1, `+0xe0` to -1, `+0xe4` to 1 and `+0xf4` to `0x320` (800). It returns 0 and creates no wait. The value at `+0xf4` is the stop time, read as milliseconds [inferred].

## Differences

[code] Switch stops over 48 frames. Steam's stop value is 800, which is milliseconds [inferred]. At 60 frames per second these are the same length (800 ms is 48 frames), but that conversion is derived here, not read from either build.

## Usage

[data] 1 call in the Mahoyo corpus, `_FLSP();`. This is a static count, not an execution count.

## Unverified

[inferred] Whether the Steam stop has the same fade curve as the Switch stop.
