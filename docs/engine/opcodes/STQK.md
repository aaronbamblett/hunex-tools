# STQK

STQK starts a shake on one slot in WoH.exe. Tsukihime's Switch build ignores the command, so on that build the call does nothing and the slot does not move. Mahoyo's Switch build does run it (see Mahoyo Switch). A script that uses STQK adds motion in WoH.exe that Tsukihime's Switch build never shows. It has a stock Steam opcode (`0x270`), so no patched executable is needed.

Source spelling: `_STQK(29,0,10,100,200,0,2)`.

## Operands

| Position | Meaning | Unit or values | Default |
|---|---|---|---|
| 0 | Slot | slot number | unknown |
| 1 | X amplitude | stage units [knife] | unknown |
| 2 | Y amplitude | stage units [knife] | unknown |
| 3 | Period | milliseconds [knife] | unknown |
| 4 | Lifetime | milliseconds; -1 runs until stopped [knife] | unknown |
| 5 | Delay | milliseconds [knife] | unknown |
| 6 | Mode | 0 random, 2 sine; 1 is a follow mode on Mahoyo's Switch build [knife] (other values not seen in the corpus) | unknown |

The positions follow the order in which the Steam handler reads its fields [code]. Position 6 is the mode; the handler tests it against 0 and 2 [code].

## Using it

Example: `_STQK(29,0,10,100,200,0,2);` gives slot 29 a sine shake with Y amplitude 10. On WoH.exe it runs for the given lifetime. On Tsukihime's Switch build the call does nothing.

Traps:

- [code] Tsukihime's Switch build never runs this command, so a script with STQK moves in WoH.exe only.
- [code] Passing STQK through unchanged adds motion that Tsukihime's Switch build never requested. Matching the name alone is wrong.
- [inferred] The three corpus uses should be inert even though their operands look like a valid Steam effect. This is not yet checked at runtime.

## Switch build

[code] The Tsukihime dispatcher has no effect for STQK: it reaches the unknown-command path at T `0x76730`, so the statement is skipped. No shake is installed and no wait is created.

### Mahoyo Switch

[data] The Witch build dispatches STQK at W `0x5afd4`, which calls `0x43820`.

[knife] In the Witch build, the layer's quake slot is set from the operands. Its defaults are period 34 ms, lifetime -1 and delay 0. Slot -1 sets layers 0 and 1, and every other layer that is drawn or holds an image. Type 1 makes layers 2 and up followers of layers 0 and 1 (with ax = ay = -1 and type 0).

## Steam build

[code] Opcode `0x270` is the stock opcode for this command. The handler (S `0x140103bc0`) pops the seven fields and writes the request at `+0x1a0` to `+0x1c0`. The callback (S `0x1401455e0`) starts with an ordinary prologue. Its random and sine branches are at S `0x140145b16` and `0x140145c5c`, and the mapping from the mode operand to those branches is [inferred]. The hunex-chs recipe is `_STQK:0`.

[data] Mahoyo: 614 calls in the 250 Mahoyo script files (`raw/1_0.chs`, first at assembly line 3762). These are static counts, not reachability.

## Differences

[code] Tsukihime's Switch build has no STQK effect, and WoH.exe has one. Scripts that use the command differ on the two builds (T `0x76730`; S `0x140103bc0`).

[knife] Mahoyo's Switch build has an STQK effect too, so the command is not ignored on that build.

## Usage

[data] 3 occurrences in all, none in scr0001 to scr0123, out of 549 `dump/scr*.txt` files. These are static occurrences, not execution counts.

[data] Example: `dump/scr0508.txt` statement 1208, `_STQK(29,0,10,100,200,0,2);`. Nearby commands are FANX, STMA, STQK, WKST and WKST.

## Unverified

[inferred] No runtime run has compared the three corpus calls on Tsukihime's Switch build and WoH.exe.
