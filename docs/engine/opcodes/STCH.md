# STCH

Creates a sprite slot, or replaces its picture, with a registry image, a position, a zoom, an opacity and a draw priority. It can also set a clip window (region) with a border and a palette, link the slot to a clip source or a parent, and set a clip angle. It shows the picture at once from the next stage update and does not wait. Stock Steam opcode `0x240` exists, but in the stock Steam build the clip angle is not applied, regions above a size limit are not stored, and the group feather and palette 7 frame differ from Switch (see Differences).

Source spelling: `_STCH(1,WHITE,240,136,1000,255,2,,CC)`.

## Operands

| Operand | Switch build | Steam build |
|---|---|---|
| 0: slot | Slot 0 to 39 | Slot 0 to 63 |
| 1: image | Registry image name | Image or symbol name |
| 2 and 3: position | x and y in script units. The screen is 480 units wide and 272 high, with its centre at (240, 136) [knife], so one unit is 4 pixels at 1920 by 1080. Fractions are not accepted: the value is read as a whole number [code]. | Stored as the position |
| 4: zoom | Uniform zoom in per-mille, stored as a halfword | Default 1000 |
| 5: opacity | Clamped to 255. Default 255. | Default 255 |
| 6: priority | Draw order. Default `slot*10` when empty. | Default 0 when empty |
| 7 | Not read by the Switch core [code]. Empty in all but one corpus call. | Auxiliary field. Its effect is not established. |
| 8: anchor text | Not read by the Switch core [code]. The corpus writes `CC` in every call that sets it. | Anchor text, default `CC` |
| 9 and 10: variant | Image variant parts, used to build the `<name>_XX_YY` file name | Variant parts, default 0 |
| 11: clip source | Signed halfword at `+0x89c`, default -1. A value of 0 or more links the slot to that clip source. | Clip group link. Default -1. |
| 12 to 15: region | Clip window x, y, width and height at `+0xa2c` to `+0xa32` | Region record |
| 16: border | Width of the feather band, in 1920 by 1080 pixels. Stored as a halfword, reset to 0 when absent. | Region field |
| 17: border colour | Border colour frame: 0 none, 1 black, 2 white, 3 red, 4 to 6 tints, 7 and above black. Stored as a byte, reset to 0 when absent. See Border frame. | Region palette |
| 18: parent | Reference slot. Default -1. Copies that slot's state when it is set (see Switch build). | Not stored: Steam pops 18 fields, 0 to 17 [code]. |
| 19: clip angle | Clip window angle, in centidegrees, stored at `+0xbe4`. Reset to 0 when absent. A linked slot uses its clip source's angle (see Clip sources). | Not stored, as for operand 18 [code]. |

## Using it

Example: `_STCH(1,WHITE,240,136,1000,255,2,,CC);` creates slot 1 from the image `WHITE` at position 240, 136, zoom 1000, opacity 255, priority 2, with anchor `CC`. [data] Corpus example: `dump/scr0000.txt`, statement 37, after WKST and before FADS (the screen fade).

Traps:

- [code] An empty priority is `slot*10` on Switch. Stock Steam uses 0.
- [code] On Switch a variant miss, where the `<name>_XX_YY` file has no registry row, stores a sentinel and the slot draws nothing.
- [code] On stock Steam, a region whose width is 0x1000 or more, whose height is 0x800 or more, or whose border is 0x1000 or more, is not stored. The slot then takes the ordinary sprite path.
- [code] On Switch a clip angle rotates the clip window. The stock Steam region setter has no angle field, so the window stays level.
- [code] On Switch a linked slot's opacity is its own opacity multiplied by the clip source's opacity (see Clip sources). A member of a clip group therefore fades with its source.
- [code] The fresh-create reset sets the clip inset, mode and angle to 0 (T `0x61268`–`0x61270`), so an omitted operand 16, 17 or 19 does not keep an earlier value.
- [knife] An omitted position or zoom keeps the slot's previous value. An omitted opacity is 255 and an omitted priority is `slot*10` even on a reused slot. Slot 0 therefore starts hidden, because priority 0 is not drawn (see STCP).
- [data] Only two authored calls set a clip angle, both in dump/scr0137.txt.

## Switch build

[code] Dispatch T `0x79b4c–0x79b78` parses the operands and calls the core at `0x60530` in create mode 1. The state held per slot is the image id, position, pivot, zoom, alpha, priority, region, parenting and animation.

[code] A fresh create resets the auxiliary state and the animation (`0x61220–0x61310`). A reference create copies the state of the referenced slot and remaps its children (`0x60c50`, `0x615a8–0x616c0`). Dispatch continues without waiting (`0x79b64–0x79b78`).

[code] A fresh sprite's pivot comes from the image record's origin (T `0x61a54–0x61a7c`, record `+0x34` and `+0x38`).

[code] Position: operand 2 and 3 are converted by 640/1280 and 480/720 (`0x619b4–0x61a44`). Opacity is clamped to 255 (`0x61978–0x6199c`). Priority is stored from operand 6 (`0x61b50–0x61b5c`). An empty priority stores `slot*10` (`0x619a8–0x619b0`).

[code] A variant miss stores the sentinel `0xffff` (`0x61924`). The draw loop skips negative image ids (`0x6f05c–0x6f070`), so the slot draws nothing.

### Clip sources

[code] A linked entry's opacity is `own/255 × source/255` when the clip-source byte is non-negative (draw-list builder, T `0x8650c–0x8653c`). The source's own opacity is not changed by its own link.

[code] When the destination's inverse-SACL (parenting) bit is clear, a linked slot also receives its source's region origin, in screen pixels, added to all four output vertices before clip-angle rotation (T `0x86390–0x86430`). Destination scale, pivot and rotation do not multiply it.

[code] When a layer is the clip source of a group, the engine hands its border value and its colour byte to the member layer (T `0x86628–0x8662c`, `0x86630`). It then clears the source's own colour byte when that colour is 1 or more (T `0x86634–0x86640`). The source's frame is therefore drawn after the member's content, and the source shows only its feather. Operand 17 values 7 and above draw a black frame, as in the table above.

### Border frame

[code] Operand 17 selects the frame colour through a table at T `0x2372e9` (T `0x88c58`–`0x88c80`). Zero draws no frame. Values 1 to 6 index the table, and values 7 and above fall through to black (T `0x88c84`). Colours are stored as floats and multiplied out at draw time (T `0x88e2c`–`0x88e48`). The colours, as 0 to 255 levels:

- 1: black (0, 0, 0).
- 2: white, at the draw intensity, which is a runtime value and not a constant. [inferred] Full intensity gives (255, 255, 255).
- 3: red, at the draw intensity: (intensity, 0, 0).
- 4: (45, 19, 0).
- 5: (246, 244, 232).
- 6: (255, 232, 210).

[knife] Reads 1 as black, 2 as white, 3 as red and 4 to 6 as tints, which agrees with the table.

### Clip window

[code] Operand 16 is the feather width. With a border colour set, an unrotated clip smaller than the screen is inset by it on each axis (T `0x884ac`–`0x884e4`); [knife] describes the same scissor inset.

[code] The draw-list builder reads the clip angle from `+0xbe4` (T `0x861c4`, `0x861e8`). A linked entry reads its clip source's angle, not its own, when the source byte is non-negative (branch `0x861cc`). The angle then rotates the clip quad (T `0x885c8`). The rotation is about the centre of the clip rectangle, and a positive angle is clockwise on screen (see [STRR](STRR.md)).

[code] On each on-screen edge the feather band runs from the authored edge inward by one border (T `0x886a0–0x886dc`). On an axis narrower than the 1920 by 1080 target, Switch insets the scissor rectangle and the inner fill by the border (T `0x884b4–0x884e4`). The feather band itself is not moved.

[code] The gradient size is the largest in the set 10, 32, 40, 64, 128, 256 that does not exceed the border in target pixels. Borders below 10 use the 256 gradient, index 5 (T `0x878f4–0x87994`). Each strip is scaled border / size (T `0x88738–0x88758`).

[data] Frame and mask textures 0 to 5 and 6 to 11 of the Switch `BORDER_PARTS` set match Steam's gradients within 4 alpha levels, except the 256 mask gradient, which is steeper on Switch.

[data] Palette 1 draws a black two-tier frame. Palette 0 draws no frame. Palette 7 on a clip source shows the mask only, with no frame on any axis, and its fade band is narrower than palette 0's, sitting inside the authored edge. The frame is drawn on the member (see Clip sources).

### Group members

[code] Operand 11 links a slot to a clip source. The source's group draws its own image, and each member is drawn inside the source's window.

[inferred] The group composite applies the source's alpha again after the member's own alpha, so a partly faded source weights its members twice.

## Steam build

[code] Opcode `0x240` → S `0x140101610`, with core `0x140100830`, registered at `0x140106757`. The recipe `_STCH:0` accepts 2 to 18 operands. Its absent or empty defaults, in order, are `0, empty-name, 0, 0, 1000, 255, 0, 0, CC, 0, 0, -1, 0, 0, 0, 0, 0, 0`. These are compiler defaults, not proof of the Switch defaults for a fresh or reused slot.

[code] The core stores the position and pivot, scale, rotation, opacity, priority, variants and region in a slot record of stride `0x220` (`0x14010132d–0x140101493`). Anchor calculation uses the registry dimensions. Missing metadata produces a diagnostic and processing continues (`0x140100ac4–0x140100b01`). The handler returns 0 (`0x140101554`). Rendering and resource work follow the stage sync.

[code] A fresh STCH pivots on half the record's logical size (S `0x140100d12–0x140100d8c`). Variant and reference creates use the record origin instead (S `0x140100b89`, `0x140100cd9`, `0x14014904d`).

[data] Every Mahoyo record has origin equal to logical size divided by 2 (10,821 checked).

[code] Region setter (S `0x1400762f0`): it returns early, without writing the region record, when the width is `0x1000` or more (`0x14007632d`), the height is `0x800` or more (`0x140076346`), or the border is `0x1000` or more (`0x140076360`). Switch keeps region fields as signed halfwords with no such cap (T `0x88268–0x8826c`, `0x88408–0x88424`).

[code] Steam's region renderer draws a native group in this order. The source is drawn alone into an auxiliary surface. The group surface is cleared and the source is drawn again (S `0x14008b903`). Each visible member is then drawn weighted by its opacity and by the feather mask (S `0x14008b9d1–0x14008bc96`). After the loop the surface is composited with its alpha (S `0x14008bd36–0x14008bfc8`).

[code] Steam's feather is cut from the region edge to the border inset. Its region rectangle is not moved, so a narrow axis is not inset (`setl` at S `0x14008b0cc`).

[code] Steam's gradient picks the smallest size not below the border, falling back to 256 (S `0x14008a5a0`). Switch picks the largest size not above the border (see Clip window). So borders 15 and 30 use the 10 gradient on Switch and the 32 gradient on Steam.

[code] Steam's frame textures are Mahoyo's `alphagradation` set (S `0x1400fd5c7–0x1400fd6ca`).

[data] Mahoyo's tiled images carry a one-pixel border that repeats the neighbouring tile. For example, column 510 equals column 512 and column 0 equals column 1. [inferred] Steam draws each 512 by 256 tile's interior from (1,1) in 510 by 254 steps.

[code] A record with flag `0x02000000` is a language atlas. STCH of such an image draws one language cell of a four-cell texture.

[data] Mahoyo: 33,549 calls. `raw/1_0.chs@0x21c` creates slot 0 with image `img0408`, then STRT at `0x264` and STGS at `0x29c`.

### Mahoyo Switch

[code] Mahoyo's handler (W `0x40d90`) reads field 18 (W `0x40df0`) as STCH does on Tsukihime. [knife] Mahoyo takes the exact image centre as the stage anchor, where Tsukihime cuts it to whole units, and it never writes the stage shift word.

## Differences

[code] Clip angle: the stock Steam region setter has no angle field. Switch renders the clip rotated (T `0x885c8–0x88840`).

[code] Region size: stock Steam stores no region at or above the limits in the Steam build section. Switch has no such cap.

[code] Default priority: `slot*10` on Switch, 0 on Steam.

[code] Slot count: Switch 40 slots (T `0x6058c`); Steam 64 slots (S `0x140101580`).

[inferred] Steam's stock gradients do not draw Switch's palette 7 band shape.

[data] Frame ramps: Switch's ramps are about 0.75 of the border, while its band spans 2 borders. Steam's two tiers are each one border wide. [inferred] The cause is not established.

## Usage

[data] 54,494 occurrences in total, 7,757 of them early. 1760 standalone calls (no clip source, no operand 11) carry a positive border with a region smaller than 1920 by 1080 on at least one axis. The common setup is STCP → STCH → STRT (10,949). Example: `dump/scr0000.txt`, statement 37. Operand 7 is empty in 54,493 of the 54,494 calls. The one non-empty value, `CC` in dump/scr0367.txt, comes with opacity 0. Operand 8 holds the literal `CC` in every call that sets it.

## Unverified

[inferred] How the palette 7 band is formed. The band follows a quarter of a narrow axis under four borders, and that rule is not confirmed on Switch.

[inferred] A 3 to 4 level offset on group windows may come from the compositing domain, because Switch composites in `u` (see [SNX3](SNX3.md)). Not measured. See also [STBR (the blend mode)](STBR.md).
