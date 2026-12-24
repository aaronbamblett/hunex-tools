# SNX3

Sets a slot's contrast. SNX2 sets its brightness. On Switch it stretches or compresses the picture's contrast about the middle: positive values stretch, negative values compress. Stock Steam opcode `0x254` exists and stores the value raw; its pixels are not shown to match Switch's (see Differences).

Source spelling: `_SNX3(21,32)`.

## Operands

| Operand | Switch build | Steam build |
|---|---|---|
| 0: slot | Slot, default -1. A negative slot skips the writes. | Accepts unsigned slots 0 to 63. |
| 1: contrast | Stored as the multiplier 1 + value/100 (T `0x4180`). Default 0, which gives 1. Corpus range -78 to 127. | Stored unchanged in the slot record at `+0x50`. |

## Using it

Example: `_SNX3(21,32);` sets the contrast multiplier of slot 21 to 1 + 32/100. [data] Corpus example: dump/scr0001.txt, statement 4764, between SNX2 and SNX4.

Traps:

- [code] On Switch a negative slot does nothing.
- [data] Seven of the 845 corpus calls pass 0, which leaves the stretch at identity.
- [code] On Steam a slot above 63 is rejected. A slot within 0 to 63 that lies beyond the loaded slot vector leaves a null record pointer before the writes. [inferred] Such a script can corrupt state or dereference the null pointer.

## Switch build

[code] T dispatch `0x799c8` calls `0x4180`. For nonnegative slots, the handler snapshots scene state, computes `1 + operand1*0.01`, and writes the result as a float to slot `+0x24c` (stride `0x24c`). It mirrors the value at `0x1256784 + slot*16 + 0x1458` (`0x4208–0x424c`). It returns zero, and dispatch continues at `0x799cc`.

[code] The float is loaded with the SNX2 float into resource creation (T `0x3fd5c–0x3fd70`, then `0xb5600` and `0xa9650`). No wait and no audio start is established in this chain.

### Measured model

[data] The Switch curve was fitted from captures of single full-screen slots with a fixed SNX3 value. The model works in a linear domain:

```text
u  = D(x)^K                      D = sRGB decode, K = 1/2.2
u' = stretch(clamp(u + SNX2/255), SNX3/255)
output byte = 255 * E(u'^(1/K))  E taken as the sRGB encode [inferred]

stretch(t, v) = (t - v) / (1 - 2v)     for v >= 0
stretch(t, v) = -v + t * (1 + 2v)      for v < 0
```

[data] Measured slopes at SNX3 values of 32, 80 and -32 are 1.336, 2.677 and 0.747. For positive v the stretch maps `[v, 255-v]` to `[0, 255]`, with slope `255/(255-2v)`, which gives 1.335 at v = 32 and 2.684 at v = 80. For negative v the curve compresses to `[-v, 255+v]`, with slope 0.749 at v = -32.

[data] Fit residuals, RMS in byte levels, for single compositions: SNX3 32 0.65, SNX3 80 1.20, SNX3 -32 0.51. SNX2 32 0.52 and SNX2 -64 0.64 are for the offset alone. Applying the same offset and stretch to display bytes instead of to `u` misses the captures by up to 12 levels.

[data] SNX2 is an offset in this model, not a gain: the model adds SNX2/255 to `u`.

[data] On Switch, a blurred slot (`STBR 18`) alone left the image unchanged against a plain slot (RMS 0.00). Blurred and unblurred slots therefore take the same curve.

## Steam build

[code] Opcode `0x254` → S `0x140102ed0`, registered at `0x14010684c–0x14010685a`. The compiler recipe `_SNX3:0` accepts two integers and emits the opcode. The handler pops the slot then the value, accepts unsigned slots 0 to 63, marks record `+0` and `+8` dirty, and writes the value raw at `+0x50` (`0x140102ef7–0x140102f57`).

[code] This field is one of six integers in the resource key that `0x1400ff590` copies and `0x14012b590` formats on the render resource path (`0x140148d8d–0x140148ddc`).

[inferred] How that key relates to Switch's normalised float is not established.

[code] Steam's composition of its tables is `table2[table1[STEC[pixel]]]` (S `0x1400a3010–0x1400a3030`) with the stock mode selection.

[data] Mahoyo: 1,830 calls. `raw/1_0.chs@0x4e68` pushes 62, then slot 25.

## Differences

[code] Switch skips negative slots but has no upper bound before its writes. Steam accepts unsigned slots 0 to 63 and assumes an existing vector entry (T `0x4208`; S `0x140102ef7–0x140102f42`).

[data] The Switch curve works on linear `u` (see Measured model). Applying the same offset and stretch to display bytes misses by up to 12 levels. The Steam composition is byte-based.

[inferred] Whether the Steam build's byte-based composition can match the Switch curve without changing how Steam blends layers is not established. Compositing is covered on the [STBR (the blend mode)](STBR.md) page.

## Usage

[data] 845 occurrences in total, 68 of them in scr0001 to dump/scr0123.txt, across 549 scripts. The most common neighbours are SNX2 before and SNX4 after (282 occurrences). These are lexical occurrences, not execution counts.

[data] Corpus values: 845 calls with 82 distinct values, from -78 to 127. The most common are 32 (106 calls), 64 (95), 40 (91), 20 (70) and -32 (52).

## Unverified

[inferred] The exact effect of SNX3 when it is combined with a blended or grouped slot. Compositing is in a different domain on Switch, and group feather differs by palette ([STCH](STCH.md)).

[inferred] Whether Steam's resource key reproduces the Switch contrast curve is not settled (T `0x4244`; S `0x14012b590`).
