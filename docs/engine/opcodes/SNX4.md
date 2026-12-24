# SNX4

On Tsukihime's Switch build this command does nothing. On WoH.exe (Steam) it sets image-variant state for a slot, which changes which variant of an image is chosen. A Steam script that uses it therefore shows different art from Switch. Stock Steam opcode `0x256` exists.

Source spelling: `_SNX4(4,11,11)`.

## Operands

| Operand | Switch build | Steam build |
|---|---|---|
| 0: slot | Not parsed | Slot, accepts unsigned 0 to 63 |
| 1: component | Not parsed | Stored at `+0xa0`. Meaning not established. Empty is treated as 0. |
| 2: component | Not parsed | Stored at `+0xa4`. Meaning not established. Empty is treated as 0. |

## Using it

Example: `_SNX4(4,11,11);` on Steam sets slot 4's variant state from its two components. On Tsukihime's Switch the same line does nothing. [data] Corpus example: dump/scr0001.txt, statement 66, between STZ4 and STCH.

Traps:

- [code] Tsukihime's Switch build never parses the operands, and the command writes no state, starts no audio and sets no wait. Mahoyo's Switch build does handle it (see Mahoyo Switch).
- [code] On Steam the two components drive the image-variant choice. Keeping the line in a Steam build changes which variant appears.
- [inferred] A Steam build that matches Switch drops the command. Re-enabling it because the compiler accepts it changes the picture.
- [data] Mahoyo: 9,470 calls. `raw/1_0.chs@0x7458` supplies slot 33, component 0 and component 20.

## Switch build

[code] The Switch dispatch has no SNX4 handler. The first-letter table at T `0x2355d0` and the S-family comparisons fall through to `0x76730`. The live entries for SNX2 and SNX3 reach their own handlers (`0x78f4c`, `0x799c8`) instead. Operands are not parsed. There are no command state writes, no audio or visual requests and no waits.

### Mahoyo Switch

[code] Mahoyo's dispatch does reach SNX4: W `0x58ed8` compares the opcode and falls into the handler at `0x58ee0`, which defaults the slot to -1 (`0x58ef8`). It then reads the component operands (W `0x58f18` to `0x58f2c`). [knife] Mahoyo's Switch build stores two values per layer that nothing reads, so the command has no visible effect there.

## Steam build

[code] Opcode `0x256` → S `0x140102ff0`, registered at `0x140106876–0x140106884`. The compiler recipes `_SNX4:0`, `_SNX4:1` and `_SNX4:2` supply three stack values and treat an empty component as zero. The handler accepts unsigned slots 0 to 63, marks record `+0` and `+8` dirty, stores operands 1 and 2 at `+0xa0` and `+0xa4`, and returns 0 (`0x14010302b–0x140103098`).

[code] Those fields drive image-variant selection. `0x140148d43–0x140148da2` chooses explicit or inherited values and passes them to the name formatter at S `0x1400a1500`. The variant geometry and appearance that result are not established.

## Differences

[code] Switch has no handler for this command, and Steam has one that changes variant selection. A Switch script's SNX4 lines have no effect on Switch but do change the picture on Steam.

[inferred] Whether a Steam build should keep this command depends on whether the author wants Steam's variant state. A build that matches Switch drops it. Variant and resource use could change later behaviour if the command is kept.

## Usage

[data] 8,758 occurrences in total, 967 of them in scr0001 to dump/scr0123.txt, across 549 scripts. The most common neighbours are STRT before and STCH after (1,448 occurrences). These are lexical occurrences, not execution counts.

## Unverified

[inferred] The meaning of the two components and the variant each combination selects.

[inferred] Compare the Steam variant with Switch's for dump/scr0001.txt statement 66, logging the variant indices and the image names that load (T `0x76730`; S `0x140148da2`).
