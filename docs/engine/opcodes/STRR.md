# STRR

Rotates a slot's clip window, the rectangle through which a group's content shows, without rotating the sprite image. Use it for a tilted panel or window in the scene. The unmodified WoH.exe has no opcode for a clip-window angle [code]. A script that uses this command therefore needs a patched executable; without one the window draws axis-aligned.

Source spelling: `_STRR(16,-1386)`.

## Operands

| Position | Meaning | Values and notes | Default |
|---|---|---|---|
| 0 | Slot | 0 to 39 on Switch. [code] | required |
| 1 | Clip angle | Signed centidegrees (100 units per degree; 36000 units per turn). Wrapped to −18000 to 18000 on Switch. −99999 maps to −32768, which means the window follows the child's own rotation. [code] [knife] | required |

Example: `_STRR(16,-1386);` (scene 4, statement 1646) rotates the clip window of slot 16 by −1386 centidegrees. Its child slot 17 refers to slot 16.

## Using it

- The statement returns zero at once. It installs no wait and plays no audio. [code]
- A zero angle uses the axis-aligned scissor. A nonzero angle uses rotated clip quads. [code]
- The rotation is about the centre of the clip rectangle, positive clockwise on screen. [code]
- Operand 19 of `_STCH` and `_SCH2` writes the same clip-angle field on Switch (T `0x61880`). A following `_STRR` replaces it. [code]
- A fresh create of a slot sets its clip angle to 0 on Switch (T `0x61270`). A reference create copies the reference slot's angle (T `0x60ea8-0x60eac`). [code]
- The corpus uses this command 448 times, 41 of them in scr0001 to scr0123. Example neighbours: `_STZ4`, `_STRT`, `_STRR`, `_STCH`, `_STBR`. [data]
- Mahoyo's Steam scripts have no occurrence of the matching opcode in the 250 dumped CHS files. [data]

## Switch build

[code] The handler at T `0x63190` accepts `(slot, clipAngle)` for slots 0 to 39. It writes a signed centidegree angle at saved state `+0xbe4 + 2 × slot` (store at `0x632cc`). It wraps angles to −18000 to 18000 and maps −99999 to −32768. It then snapshots the state and marks it dirty.

[code] The draw list at T `0x861c4-0x861ec` takes the slot's angle or its parent's angle.

[code] The renderer at T `0x885c8-0x88840` draws rotated clip quads. A zero angle uses the axis-aligned scissor at T `0xb1650`.

[code] Rotation is applied to the clip quad itself about the rectangle centre, not to the sprite. So the image keeps its own angle, and only the window turns.

[code] The handler does not wait and does not request audio.

## Steam build

[code] No stock Steam opcode for a clip angle was established. The region setter at S `0x1400762f0` takes no angle. Image rotation, STRT at S `0x140102920`, is a different operation. The region composite path at S `0x14008aebb-0x14008c1ad` is the candidate render facility, but equivalence is not established.

[code] The native region mask is axis-aligned. The region renderer clears the mask target, clears the border-inset rectangle to white (S `0x14008b13f`), draws eight feather strips (S `0x14008a4d0`), and MIN-blends the mask's alpha into the group's content target (S `0x14008b5cf`). A quad rotation applied to the node does not reach this mask. [inferred]

## Differences

[inferred] On the unmodified Steam build, a rotated window draws axis-aligned.

[inferred] Rotating the sprite instead would rotate its image too, and would not restore the intended clipping. So the Switch behaviour is a clip-window rotation, not a sprite rotation.

## Usage notes


[data] Seen in a Switch capture (scr0038): the 90-degree window the script sets does not appear on either platform at that site. The clip hides it, so the rotation is not visible there.

[data] Seen in a Switch capture (scr0004, statement 1646): by the time the rotated slot separates, both engines are already white, so the rotation cannot be seen at that site.

## Unverified

- The render-target size and the exact relation between the target's content transform and the composited quad are not resolved statically. [inferred]
- Whether a clip-angle reset by `_STCC` matches Switch on Steam is not checked. Switch's `_STCC` resets the region and clip angle (see the STCC page), and a fresh create zeroes the angle. Only a reference create of a cleared slot could read a stale value. [inferred]
- Child composite render and exact inherited clip geometry are not settled for every child layout. [inferred]
