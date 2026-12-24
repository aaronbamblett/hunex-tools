# STNS

Turns on a noise (grain) effect for a sprite slot. The mode number picks the grain pattern and how often it changes. The command sets the effect and carries on: it does not wait or play sound. The Steam build has a handler for opcode `0x257` [code]. The stock Steam build uses different noise textures and refresh timing, so its grain looks different from Switch's (see Differences).

Source spelling: `_STNS(17,11)`.

## Operands

| Operand | Switch build | Steam build |
|---|---|---|
| 0: slot | Slot 0 to 39, default 0 | Slot 0 to 63 |
| 1: mode | Noise or effect mode, default 0. An unsigned low halfword above 12 is replaced with 0. | Split by signed division by 10. The quotient sets the refresh cadence; the remainder selects the texture. |

## Using it

Example: `_STNS(17,11);` turns on the grain of mode 11 for slot 17. [data] Corpus example: dump/scr0054.txt, statement 1073, after STBR (the blend mode) and before SEPL. [knife] A value of 0 clears the grain, and the change shows when the dispatch returns.

Traps:

- [code] On Switch a mode above 12 is replaced with 0 before use.
- [code] On Steam, mode 11 gives a remainder of 1 (texture) and a quotient of 1 (cadence). Steam uses no matching bound on the mode.
- [code] Steam's stock refresh period for mode 11 is 150 ms, from its converter constant (`0x285320`). Switch refreshes mode 11 every 2 ticks.
- [data] Corpus: 196 calls, 26 of them early. Mode 11 occurs 161 times, mode 2 28 times and mode 1 seven times.

## Switch build

[code] T dispatch `0x79858–0x79860` calls `0x64670`. The handler validates the low halfword as unsigned against 12 (`lsl w9,w0,#16; cmp w9,#0xc0,lsl#12`) and replaces larger values with zero. It then stores the low byte into saved `+0x13b4 + slot` and live `+0x1b0`.

[code] It also stores a companion byte: 3 for modes 2 and below, and 1 for modes above 2 (`0x64748–0x64798`). The saved companion is at `+0x13dc + slot` and the live companion at `+0x1b1`. The stage snapshot and dirty state are maintained. The handler returns 0 and dispatch continues (`0x646b8–0x646ec`, `0x64768`, `0x6479c–0x647ac`, `0x79860`).

[inferred] "Noise or effect mode" names the sprite rendering control. It is not a named noise algorithm. The handler sets no sound and no completion wait (T `0x64670–0x647ac`).

### Refresh cadence

[code] The per-frame tick contribution is capped at 2 (T `0xaead0`). The consumer at T `0x36fc8–0x37050` adds it to the companion counter and refreshes when the counter is strictly greater than 3 (modes 2 and below) or greater than 1 (modes above 2). It then keeps the counter modulo that threshold.

[inferred] Modes 1 and 2 therefore refresh every 3 ticks, and mode 11 every 2 ticks, taking 60 Hz as the tick unit.

[code] The texture is `0x188` unless `mode % 10 == 2`, which selects `0x189` (T `0x37144–0x3717c`).

## Steam build

[code] Opcode `0x257` → S `0x1401030a0`, registered at `0x14010688b–0x140106899`. The recipe `_STNS:0` takes two integers. The handler accepts slots 0 to 63 and splits operand 1 by signed division by 10. It stores the quotient at command slot `+0x38` and the remainder at `+0x34`, then sets the dirty and update flags and returns 0 (`0x1401030c7–0x140103145`).

[code] The sync uses the quotient through the converter at `0x1400a1a20`. The converter's doubles are 50.0 (`0x2852e0`), 100.0 (`0x285310`) and 150.0 (`0x285320`). The remainder goes through the resource-name lookup at `0x1400a12b0`. The sync installs a texture and parameter through `0x140075460` (`0x14014a4a6–0x14014a5d2`). This is a graphics request, not a wait.

[code] The stock Steam table at `0x1405805c0` holds `noise0.mzp` and `noise1.mzp` (UTF-16 names at `0x14022c9e0` and `0x14022ca80`), selected by the remainder. Mode 11 and mode 1 both use the first texture, and mode 2 the second.

[code] The phase advances `+0x204` modulo 4 once per refresh (S `0x140078084–0x1400780a3`), and the matrix layout is chosen from that phase (S `0x140077e5d`).

[data] Mahoyo: 90 calls. `raw/1_0.chs@0x60ec` supplies slot 26 and mode 1 after STBR.

## Differences

[code] Switch's mode 11 is a companion value of 1 with a 2-tick cadence. Steam's mode 11 is a quotient of 1 and a remainder of 1. The two represent the same mode in different ways. Steam's stock period for quotient 1 is 150 ms, against Switch's 33.333 ms.

[code] Switch restricts the halfword to 12 and below. Steam uses signed division with no matching bound in this handler (T `0x64758–0x64798`; S `0x140103112–0x14010313f`).

[code] If a resource lookup fails, the previous texture and effect can stay in place instead of the intended ones (S `0x14014a502–0x14014a5d7`).

## Usage

[data] 196 occurrences in the corpus, 26 of them early. Mode 11 occurs 161 times, mode 2 28 times and mode 1 seven times. The most common adjacency is STBR → STNS → STCP (88 occurrences). These are static occurrences, not execution counts.

## Unverified

[inferred] The Switch consumers of the mode and companion fields (T `+0x1b0`, `+0x1b1`) and the Steam resource lookup (S `0x1400a12b0`, `0x1400a1a20`) are not fully traced.

[inferred] The noise textures: whether `noise0` and `noise1` match the Switch assets pixel for pixel, and what intensity each mode gives.
