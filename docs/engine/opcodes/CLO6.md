# CLO6

CLO6 opens the message window at once and fades its text in over a time in milliseconds. Scripts use it where a message box should appear with a soft fade-in. The statement does not wait.

Source spelling: `_CLO6(300);`.

## Operand

One integer: the fade time in milliseconds. A value of zero or less opens the window with no fade. The corpus uses `_CLO6(300);` most often. [data]

## Using it

Example: `_CLO6(300);` opens the window and fades the text in over 300 ms.

Traps:

- [knife] With a skip or a scene seek running, CLO6 opens the window at once, whatever the time.
- [knife] CLO6 clears the Witch build's F1103 variable to 0 when it runs. A script that depends on F1103 must set it again.
- [knife] A missing operand counts as zero, so the window opens with no fade.

## Switch build

[code] The Mahoyo Switch build reaches CLO6 through a range jump at W `0x582d0` for the codes `LO2` to `LO5`, which lands on the handler at W `0x58884`. The handler first builds the operand list (W `0x7dd4`), then tests whether the operand is present (W `0x7ef0`). How the value is read after that is not covered by this page.

[knife] Knife implements the command as the window opening with its text fading in over the operand time. It sets the page to visible at full alpha, and it starts the fade only when the time is above zero and the page is not already fading. Otherwise it jumps to the end state.

[data] Tsukihime's Switch build has no handler for the code: the dispatch returns to the unknown-command path (T `0x76730`), so the statement does nothing there.

## Steam build

[code] Opcode `0x153` (recipe `_CLO6:0`, one integer operand, call 339). The handler is at S `0x14010b480`.

[code] The handler pops the operand. A value above zero sets the page's visible flags at `+0x2a0`, `+0x2a4`, `+0x2a8` and `+0x2cc`, writes full alpha (`0x10000`) to `+0x2d8` and `+0x2e0`, and writes the time to `+0x2dc`. If the counter at `+0x14c` is not zero, the time written is 0, so the fade is instant. A value of zero or less skips those writes. The handler returns 0 and creates no wait.

## Differences

[code] Both builds take one time operand and do not wait. [knife] The Switch build also opens at once for zero or less.

## Usage

[data] 12 calls in the Mahoyo corpus: `_CLO6(300);` 10 times, `_CLO6(2000);` and `_CLO6(0);` once each. These are static counts, not execution counts.

## Unverified

[inferred] What the renderer does with the fields at `+0x2d4` and `+0x2dc`, so the Steam fade length on screen is not confirmed. The Switch helpers at W `0x7dd4` and `0x7ef0` are covered only at their call sites.
