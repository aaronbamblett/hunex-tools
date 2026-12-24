# VPLY

`_VPLY` stages a voice line for the next message. It does not play anything itself: the next message plays the voice and makes it the line's replay voice. A script uses it before a line of dialogue. The stock Steam opcode is `0x1a0`.

Source spelling: `_VPLY(D10_00_00_0000_0,03fb5)`.

## Operands

| Position | Meaning | Allowed values and default |
|---|---|---|
| 0 | Voice stem | The voice file name, for example `D10_00_00_0000_0`. Its first three characters select the speaker group (see Voice groups). [code] |
| 1 | Label or id | Present in the corpus. Its role is unknown: the staging code does not settle it. [code] |
| 2 | Control | Present in one corpus call, where it is 0. The other calls have two fields. [data] |

## Using it

- [knife] `_VPLY` plays nothing by itself. The next message plays the voice.
- [knife] A voice is skipped when voices are off, or when its speaker's row is muted in Config.
- [code] Neither build waits for the voice. A barrier needs `_VCWT`, and a voice that is already staged does not hold the script.
- [data] 16,689 uses in the corpus, 3,729 of them in `scr0001` to `scr0123`. Example: `dump/scr0001.txt:1`, statement 538, `_VPLY(D10_00_00_0000_0,03fb5);`.

## Switch build

T addresses are offsets in the Switch module `main.bin`.

[code] `_VPLY` and `_VPL2` share the staging entry at T `0x773d0`. The entry reads the voice stem, resolves the speaker state at T `0x2510`, and calls T `0x29fc0` at T `0x77458` with the sound id and the heard bit. The sound id comes from the stem through the lookup at `0x2570`. Stores at `0x780f4` to `0x78120` update the pending, current and replay ids (`0x125a584`, `0x125a588`, `0x125a58c`). Ordinary `_VPLY` then continues dispatch.

[code] With a third operand, T `0x77498` to `0x774b8` reads field 2, and the later path writes a control value through `[0x3519e8]` at `0x780b8`. The three voice-id globals are not the operand 1 value.

### Voice groups

[code] The speaker lookup at T `0x2510` compares the first three characters of the stem, case-sensitively, with 55 prefix and category pairs at T `0x32d758` (16-byte stride). A miss is category 0. The category, from 0 to 23 (anything above 23 counts as 0), maps through the bit table at T `0x542d1c` and log2 to one of 19 settings groups, 0 to 18. Prefixes that match no entry fall in group 18.

[code] The settings block is at T `0x35a5e0`. Its voice master is at `+0x6` (default 100). Its enable mask is at `+0x24` (bit g, default all set). Its group volume is the signed 16-bit word at `+0x34+2g` (default 50).

[code] The message consumer at T `0x6e860` to `0x6ea50` skips a disabled group. Otherwise the gain is `vol[g] * master / 100` (T `0x6ea1c` to `0x6ea4c`). The play path at T `0x99b20` uses that gain as a linear volume divided by 100.

[inferred] The sound page of the Config screen has 19 rows with a slider maximum of 100 (T `0x35c378`).

### Mahoyo Switch

[inferred] The Mahoyo Switch build's `_VPLY` has not been traced in this reference.

## Steam build

S addresses are virtual addresses in the stock Steam `WoH.exe`.

[code] Opcode `0x1a0`, handler at S `0x1401086e0`. It takes a filename string and a control dword. It stages the first 0x78-byte pending record at `[[ctx+0x2508]+0x360]`, and returns without yielding (`0x140108ade`). Current and replay state is kept separately. The merge at S `0x14016bbde` to `0x14016bda3` consumes pending records.

[code] The hunex-chs recipe `_VPLY:0` pushes `(control 0, stem)`, then `0x1a0`, for a two-field source. A three-field form also carries a control value (see the recipe table in hunex-chs). Operand 1 is not sent in the bytecode.

[data] Mahoyo has 9,082 occurrences of `0x1a0`. `raw/1_0.chs@0x1d68` follows pushes of control 0 and the voice stem `F70_1_0_0000_A`.

## Differences

[code] `_VPLY` alone supplies no playback barrier on either build (T `0x78124`; S `0x140108ade`).

[inferred] Losing the control value, or assuming that filename remapping keeps the character's volume identity, can change suppression or settings behaviour (T `0x774ac`; S `0x14014743a`).

## Unverified

- [inferred] The role of operand 1 (the label or id) is not settled. The staging code uses the stem for the voice ids and does not read operand 1 as one.
- [inferred] Whether the Mahoyo Switch build's `_VPLY` stages the same way is not traced.
