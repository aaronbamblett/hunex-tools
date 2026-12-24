# SOXY

Moves a sprite slot by a small offset from its authored position, without changing its image or its position command. The Switch and WoH.exe builds read different operands for the same job: Switch reads operands 3 and 4, Steam reads 1, 2 and 5. A script that sets only the Switch operands does not move the sprite on Steam. Steam opcode `0x259` is a stock WoH.exe opcode.

Source spelling: `_SOXY(14,12,12,12,12)`.

## Operands

| Operand | Switch build | Steam build |
|---|---|---|
| 0: slot | Slot, default 0 | Slot 0 to 63. A higher slot stores nothing [code]. |
| 1 | Not read | x offset, in pixels of a 1920 by 1080 space. Default 0. |
| 2 | Not read | y offset, in the same space. Default 0. |
| 3 | x offset, about one pixel of a 1920 by 1080 screen per unit [knife]. Default 0. Stored as a signed halfword [code]. | Not read |
| 4 | y offset, in the same unit [knife]. Default 0. Stored as a signed halfword [code]. | Not read |
| 5 | Not read | Divisor for operands 1 and 2. Default 1. A value of 0 counts as 1. |
| 6 | Not read | Not stored |

## Using it

Example: `_SOXY(14,12,12,12,12);` moves slot 14 by the Switch operands 3 and 4 on Switch. On Steam the same call reads operands 1, 2 and 5 and ignores 3 and 4. The Steam x offset is operand 1 divided by operand 5, and operand 5 is 1 when it is left out, so this call moves the slot 12 pixels on both builds. [code] [knife]

Traps:

- [code] A Switch-only call with operands 3 and 4 set and operands 1 and 2 at 0 moves nothing on Steam, because Steam does not store operands 3 and 4.
- [code] On Steam, operand 5 divides the offset. A value of 2 halves the x and y offsets from operands 1 and 2.
- [code] On Switch, operands 1, 2, 5 and 6 are never read, so setting them has no effect.
- [code] On Switch, slot 40 is not a separate slot. Its writes land on slot 0's y offset and region x (T `0x79d7c–0x79d80`, region operand 12 reads the x value at T `0x61c24`).
- [code] The offset is added after the parent's rotation and scale, so it is not rotated or scaled by the node on either build.
- [knife] The offset reaches the screen at the next stage commit, not when the command runs. A commit happens at a FADS, or after an STCH, STCC or STNS.

## Switch build

[code] Dispatch T `0x799d0` reads the slot (operand 0, default 0), then operands 3 and 4 (default 0). It stores them as signed halfwords at saved state `+0x98c + slot*2` and `+0x9dc + slot*2` (`0x79a04–0x79a20`, `0x79d48–0x79d84`). Restore copies these fields into the live slot state (`0x7e3b8–0x7e3cc`). Operands 1, 2, 5 and 6 are never read on this path. The command continues dispatch without waiting or starting audio.

[code] The draw terms run on every item (T `0x86430–0x8649c`). Each term is a truncated third of a stored value, scaled by 1/6 (the float `0x3e2aaaab` at T `0x86484`, decoded) and then by 2.0 (T `0x86150`), a net factor of 1/3: the x term reads halfword `+0x9dc` as `trunc(v/3)/3`, and the y term reads `+0xa2c` as `trunc(v*448/1080)/3`. Both are added to the item's coordinates, after parent composition and before the source placement conversion (T `0x86494`, `0x86498`). These are the engine's own draw units, not pixels.

[inferred] On screen, one authored unit is about one pixel at 1080p. In a comparison with a Switch build run in an emulator, `_SOXY(n,20,20,20,20)` on a full-screen close-up worked out at about 20 pixels right and 20 down. [knife] knife uses the operands as 1920 by 1080 pixels.

### Slot 40

[code] Slot 40 is not a separate slot on Switch. The stores at `0x79d7c–0x79d80` write `op3` to `+0x98c + 2*slot` and `op4` to `+0x9dc + 2*slot`. For slot 40, those addresses are slot 0's y offset and the region x at `+0xa2c`.

### Mahoyo Switch

[code] Mahoyo's handler also reads operands 3 and 4 (W `0x5b36c`, `0x5b388`), as Tsukihime does.

## Steam build

[code] Opcode `0x259` → S `0x140103960`. The handler consumes seven fields but stores only the slot and operands 1, 2 and 5: slot `+0x70` = operand 1, `+0x74` = operand 2, `+0x78` = operand 5. A slot above 63 stores nothing (`0x1401039ca`–`0x1401039ce`). It marks the slot and transform dirty and returns zero (`0x1401039a5–0x140103a3c`). No completion task is created. The recipe `_SOXY:0` pads operands 1 to 4 with zero and operands 5 and 6 with one.

[code] Draw consumer, in the 64-slot draw loop (S `0x140149c2e–0x140149cf6`): an `INT32_MIN` value in `+0x70`, `+0x74` or `+0x78` means leave the current value. The divisor is `d = 1.0` when operand 5 is 0, otherwise operand 5. Then `x = op1/d` and `y = op2*21/17/d`, in pixels of the 1920 by 1080 space. The constants are 3.0 (`0x1402852c8`) and 2.977941 (`0x1402852c0`).

[code] The offset is stored at `object+0x168` and `+0x16c` by the setter at S `0x140074e10`. The transform (S `0x1400749e0`) adds `extent/2 + node[0x168]` for x and the same for y (`0x140074a95–0x140074adb`) to vertices that are already rotated and scaled. The offset is therefore neither rotated nor multiplied by the node's scale.

[data] Mahoyo: 182 calls. `raw/1_1.chs`. These are static counts, not reachability.

## Differences

[code] Operand selection differs: Switch uses operands 3 and 4, Steam uses 1, 2 and 5 (T `0x79d7c`, `0x79d80`; S `0x140103a24–0x140103a2c`).

[data] 71 of 208 Tsukihime calls have unequal pairs in operands 1 and 2 against 3 and 4. The other 137 are textually equal, which does not prove that the coordinates match. The first unequal call is dump/scr0049.txt statement 583.

[inferred] A call whose two operand pairs differ moves the sprite by a different amount on each build. When you move a script from Switch to Steam, copy operands 3 and 4 into operands 1 and 2 and set operand 5 to 1.

## Usage

[data] 208 occurrences in the corpus, 17 of them in scr0001 to dump/scr0123.txt. Example: dump/scr0003.txt, statement 1567, `_SOXY(14,12,12,12,12);`. Nearby commands: SBAS (the base transform) → SNX4 → SOXY → STMA → STCH. These are static occurrences, not execution counts.

## Unverified

[inferred] The exact rounding on Switch. The code truncates a third of each operand before it scales it, so the on-screen offset may move in steps of about three pixels. Only an offset of 20 has been compared with a capture.

[inferred] What the slot 40 write looks like on screen. In the one scene checked, slot 0 was a hidden backdrop.
