# IFP4

IFP4 jumps to its label on Switch, skipping the alternate block that follows it. Knife reads that block as PS4-only [knife]. IFP4 shows nothing and plays no sound by itself.

Stock WoH.exe does not skip: its compiled form falls through, so the block runs on Steam. A Steam script that needs the Switch result should write `_GOTO(label);` in place of IFP4 [code].

Source spelling: `_IFP4(,LV00200)`.

## Operands

| Position | Meaning | Values |
|---|---|---|
| 0 | Unused. The corpus leaves it empty. | Not read on Switch [code]. |
| 1 | Label: the target the Switch jumps to. | A symbolic label, for example `LV00200`. The target is the ZY marker placed after the skipped block [data]. |

## Using it

Example: `_IFP4(,LV00200);` jumps to `LV00200` on Switch, skipping the alternate block that follows it.

- On Switch the jump is unconditional. No platform or flag test runs first [code] (T `0x7898c`, `0x7c304`).
- On Steam the same statement falls through and the block runs [code] (S `0x140109a30–0x140109a4f`).
- To get the Switch result on Steam, write `_GOTO(LV00200);` instead [code]. GOTO is a plain jump on both builds.

## Switch build

[code] `empty,label` enters the handler at T `0x7898c`, scans to the comma, and copies the label through the shared path (`0x7aabc–0x7c310`). The handler has no platform predicate before the jump. It sets the continuation to the label. It draws nothing, plays no audio and does not wait (`0x7898c–0x78ac0`, `0x7c304`).

[code] The T dispatch compares the I-family suffix with the constant for `FP4` at `0x76cd0` and branches to `0x7898c`.

### Mahoyo Switch

[code] Witch on the Holy Night dispatches IFP4 at W `0x57fd8` to a handler at W `0x58c14` with the same empty-first-field shape. [data] That build uses the statement 11 times, all in that form. The handler's jump is not traced on this page.

## Steam build

[code] The hunex-chs recipe uses platform value 0 with opcode `0x131`, and the compiler jumps on false when the result differs from that value (`src/recipes_data.rs`, `src/compile.rs`). The handler at S `0x140109a30` pushes zero, so the comparison is equal and the jump is not taken. The compiled form falls through (S `0x140109a30–0x140109a4f`, `0x14007cb00`).

[data] Mahoyo uses `0x131` 39 times across 250 raw files, including `raw/1_1.chs@0x401c`. The same opcode serves IFNX, so these are not IFP4 counts alone.

## Differences

[code] Switch jumps and Steam falls through. The alternate block that Switch skips is therefore shown on Steam, and any commands in it run. A later ZY branch can reconverge, but it does not undo the commands the block dispatched.

## Usage

[data] 203 lexical occurrences in the Tsukihime script corpus, of which 9 are early (`dump/scr*.txt:1`). Example: `dump/scr0008.txt:1`, statement 521, `_IFP4(,LV00200);`, between CLO3 and the alternate STCH set-up. Every use has the empty first operand, and the target is the ZY marker immediately after the skipped block.

## Unverified

[inferred] The Switch and Steam outcomes at this boundary have not been compared on screen.
