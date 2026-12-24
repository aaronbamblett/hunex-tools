# SCH2

Puts an image into a stage slot, or changes the image already in a slot, and can link the new sprite to a reference slot or a clip source. Use it to swap a character's face or pose while the rest of the sprite stays where it is. On Switch the image swap also reuses the reference slot's state. A stock Steam opcode (`0x242`) exists.

Source spelling: `_SCH2(...)`, with 19 operands. The Steam recipe accepts 2 to 19 fields.

## Operands

| Position | Meaning | Values and notes | Default |
|---|---|---|---|
| 0 | Slot | 0 to 39 on Switch. The Steam core rejects a slot above 63. [code] | - |
| 1 | Image name | Registry name of the image. [code] | - |
| 2, 3 | Position x, y | Whole numbers in script units. The screen is 480 units wide and 272 high, with its centre at (240, 136), so one unit is 4 pixels at 1920 by 1080. [code] [knife] | kept from the reference |
| 4 | Zoom | Thousandths, so 1000 is full size. [code] | empty |
| 5 | Opacity | Clamped to 0 to 255 on Switch. [code] | empty |
| 6 | Priority | Draw order. [code] | empty |
| 7 | Not read on Switch | [code] | empty |
| 8 | Anchor | Text such as `CC`. Read on Steam, not on Switch. [code] | empty |
| 9, 10 | Variant axes | Build the `_XX_YY` variant suffix, one per axis. [code] | from the reference |
| 11 | Clip source slot | A slot whose rect and angle the new sprite follows. Distinct from operand 18. [code] | not linked |
| 12 to 15 | Clip window | x, y, width and height. [code] | empty |
| 16 | Border width | Width of the soft edge, in 1920 by 1080 pixels. [code] | empty |
| 17 | Border colour | 0 none, 1 black, 2 white, 3 red, 4 to 6 tints. [code] | empty |
| 18 | Reference slot | The slot whose saved state is copied. [code] | −1 |
| 19 | Clip angle | Angle of the clip window, in hundredths of a degree. Switch only. [code] | 0 |

Example: `_SCH2(7,img2343,,,,0,,,CC,,,,,,,,,,2);` (`scr0001`, statement 210). It puts image `img2343` in slot 7 with opacity 0 and anchor `CC`, and copies the state of reference slot 2 (operand 18).

Operands 0 to 19 mean the same as in [STCH](STCH.md), which runs the same Switch code.

## Using it

- Empty numeric fields on Steam reach the core as `0x80000000`. That means "not given", not zero. The compiler recipe pushes the literal 2147483648 for them. [code]
- A slot cleared by `_STCC(n)` gives zeroed floats and halfwords, and `+0x324` set to 1000, when a later `_SCH2` copies it as its reference. The variant is then the base image. The dependency resolver treats the pair as (0, 0). [code]
- On Switch, operand 19 sets the clip window's angle. A slot linked to a clip source uses the source's angle instead. [code]
- On Steam the recipe stops at operand 18, so clip angle is not applied. [code]
- The call does not wait for its image. Switch installs no completion wait and requests no audio. A following `_FADS` on Steam waits until the new image loads. [data]
- Clipping is enabled only when both clip dimensions are nonzero and the size is not exactly 1920 × 1080. [code]
- A clip source that moves while linked has not been compared in game (see Unverified). [inferred]

## Switch build

[code] The parser at T `0x78ee8-0x78efc` reads the fields and enters the shared sprite core at T `0x60530` with mode 0. STCH uses mode 1 (`0x79b4c-0x79b64`). SCH2 changes an image using reference state; it is not a plain alternate spelling of a fresh STCH.

[code] The position is stored scaled, as x × 640/1280 and y × 480/720 (T `0x619b4-0x61a48`), so the centre (240, 136) is stored as 120 and 90.67.

[code] Operand 9 and 10 build the variant suffix `_XX_YY` (T `0x60780-0x607c4`). The name is looked up at T `0x6098c`.

[code] Operand 11 writes a slot-like signed id at `+0x89c` (T `0x61ae0`). Operands 12 to 15 write the clip window at `+0xa2c` to `+0xa32` (T `0x61c20-0x61cd8`). Operands 16 and 17 write `+0xb6c` and byte `+0xbbc`. Operand 17 palette indexes 6 and 7 give colours `0xffffe8d2` and `0xff000000` (T `0x88c54-0x88c84`, `0x88e2c-0x88e48`).

[code] Operand 18 defaults to −1 (T `0x60574`, `0x60658`). The core copies the saved state of the reference slot (T `0x6092c-0x6097c`). The value also acts as the reference for that copy.

[code] Cleared-slot copy: the reference copy reads the same fields that `_STCC` clears (T `0x6092c-0x6097c`, with `_STCC` at T `0x61fb0-0x61ff0`). The `+0x324` halfword is set to 1000 by `_STCC`.

[code] Clip source: on creation the source's rect and border state are copied (T `0x610f4-0x61128`). Its live rect and angle are read when the draw list is built (T `0x861cc-0x861ec`). Reference creation inherits the link and remaps it from the reference to the new slot (T `0x60a64-0x60a84`).

[code] Clip angle: operand 19 sets the angle (T `0x6112c-0x61158`, `0x61880`).

[code] The core copies or initialises the saved state and marks the scene dirty (`0x79b64-0x79b78`). It does not install a completion wait or request audio.

## Steam build

[code] Opcode `0x242`, handler S `0x140101d00`. It pops 19 values, operands 0 to 18 in order. Operands 1 (image name) and 8 (anchor) are read as strings through the helper at S `0x14007ba70`, and the others are raw 32-bit values (S `0x140101d14` to `0x140101e7c`). It then forwards them to the common core S `0x140100830`, which rejects a slot above 63 with an unsigned check (S `0x1401008d1`), resolves image metadata through S `0x1400a0dc0` and updates the slot request.

[code] Final rendering goes through the slot sync path at S `0x1401494b0` to `0x14014a635`. The wrapper creates no SCH2 wait task.

[code] Regions use the native setter S `0x1400762f0`. Its width and height caps are `0x1000` and `0x800`.

[code] Linked clip sources use the native clip-group link (S `0x14014a27d` to `0x1400760c0`, node `+0x180`). Owned region, origin and alpha handling defers to the attached native group.

[data] Mahoyo uses the matching opcode 2626 times across its 250 script files.

## Differences

[code] Switch reads operand 19 (clip angle). Steam stops at operand 18, so clip angle has no effect on Steam. [code]

[inferred] Metadata differences (origin and logical size) can change `CC` anchoring. A Steam registry miss continues without those values. [inferred]

[inferred] Reference inheritance and parent or clip behaviour need checking, even when a build compiles. Clip parity beyond the cases below has not been run in game.

## Usage

[data] 4675 occurrences in the corpus, 1081 of them in scr0001 to scr0123. Counts are static, not execution counts. Example: `scr0001`, statement 210 (see Operands).

## Unverified

- Operand 11 moving-source behaviour needs a Switch capture. Switch reads the live rect and angle of the source. No in-game comparison covers a source that moves while linked. [inferred]
- The meanings of operand 11 against operand 18 for parenting are not fully settled. [inferred]
- What operand 7 does on Steam. [inferred]
- Switch's origin adjustment for a cleared reference (T `0x60984-0x609e0`) reads the registry with id −1. That read is outside the table. Its value on Switch is not established. [inferred]
- Scene scr0209, message 30: a `_SCH2` with empty position and zoom, under a `_FADS` crossfade, leaves the sprite on screen on Switch. Whether empty fields inherit the reference slot's position is not settled. [inferred]
