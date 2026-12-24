# SNX2

Sets a slot's brightness. The picture is rebuilt with the new value, and SNX3 sets the contrast beside it. On Switch the value shifts the display curve as an offset, not as a time delay. Stock Steam opcode `0x255` exists, and its handler stores the value raw; whether Steam produces the same pixels is not established (see Unverified).

Source spelling: `_SNX2(35,27)`.

## Operands

| Operand | Switch build | Steam build |
|---|---|---|
| 0: slot | Slot, default -1. A negative slot skips the writes. | Accepts unsigned slots 0 to 63. |
| 1: brightness | Brightness offset: the brightness multiplier is 1 + value/255 (T `0x4090`, `0x4118`). Default 0. Corpus range -255 to 255. | Stored unchanged in the slot record at `+0x4c`. |

## Using it

Example: `_SNX2(35,27);` sets the brightness of slot 35 with multiplier 1 + 27/255. [data] Corpus example: dump/scr0001.txt, statement 2259.

Traps:

- [code] On Switch a negative slot does nothing.
- [code] On Steam a slot above 63 is rejected. A slot within 0 to 63 that lies beyond the loaded slot vector leaves a null record pointer before the writes. [inferred] Such a script can corrupt state or dereference the null pointer.
- [data] Corpus slots are 1 to 39.

## Switch build

[code] T dispatch `0x78f4c` calls `0x4090`. A negative slot skips the writes. Otherwise the handler snapshots scene state through `0x5ecd0`, calculates `1 + operand1/255`, writes it as a float to slot `+0x248` (stride `0x24c`), and mirrors it into persistent scene storage at `0x1256784 + slot*16 + 0x1454` (`0x4118–0x415c`). It returns zero and the dispatcher continues (`0x4164`, `0x78f50`).

[code] The float is consumed with the SNX3 float during slot resource creation (T `0x3fd48–0x3fd70`, then `0xb5600` and `0xa9650`). It is not a time delay. No audio start or wait is established in this chain.

[data] Seen in the Switch build: the value is applied as an offset to an intermediate value `u` before it maps back to a display byte. A +32 offset raises byte 10 by 37 and byte 225 by 30. A -64 offset lowers byte 75 by 71 and byte 230 by 63 (fitted from captures; see SNX3 for the measured model).


## Steam build

[code] Opcode `0x255` → S `0x140102f60`, registered at `0x140106861–0x14010686f`. The compiler recipe `_SNX2:0` accepts two integers, reverses them for stack order, and emits the opcode. The handler locates a `0x220`-byte slot record, marks record `+0` and `+8` dirty, writes the second operand unchanged at record `+0x4c`, and returns 0 (`0x140102f87–0x140102fe7`).

[code] The record fields from `+0x48` merge into a six-field resource key through `0x1400ff590`, called at `0x140148d8d`. Key construction (`0x14012b590`) formats those six integers. The key includes the SNX2 and SNX3 values, the STEC (the colour grade) preset and the RGB values.

[data] Mahoyo: 1,833 calls. `raw/1_1.chs@0x2dd4` supplies slot 21 and parameter -35.

## Differences

[code] Switch checks only for a negative slot before its indexed writes. Steam rejects unsigned values above 63 and assumes the indices it accepts exist (T `0x4118`; S `0x140102f87–0x140102fd2`).

[inferred] Steam's resource key conversion and Switch's `1 + v/255` transform have to be compared before the pixels are assumed equal. The Steam raw store is not itself evidence of a scale mismatch.

## Usage

[data] 1,678 occurrences in total, 181 of them in scr0001 to dump/scr0123.txt, across 549 scripts. The most common neighbours are STZ4 before and SNX3 after (415 occurrences). Example: dump/scr0001.txt, statement 2259, `_SNX2(35,27);`, between STRT and STCH. These are lexical occurrences, not execution counts.

[data] Corpus values: 147 distinct values. The most common are 32 (125 calls), 255 (109), -32 (95), -255 (94), 40 (92) and 64 (91).

## Unverified

[inferred] Whether Steam's resource key reproduces the Switch brightness curve is not settled (T `0x3fd70`; S `0x14012b590`).

