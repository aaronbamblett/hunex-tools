# STPV

Sets a sprite's pivot point, the point it rotates and scales around, and optionally its rotation angle. Stock Steam opcode `0x250` exists. Steam keeps the pivot as whole numbers, so fractions are lost, and it does not apply Switch's image-size reduction to the pivot. Scripts that depend on exact pivot placement need the checks under Unverified.

Source spelling: `_STPV(6,459,178,)`.

## Operands

| Position | Meaning | Values and notes | Default |
|---|---|---|---|
| 0 | Slot | 0 to 39 on Switch. Steam accepts 0 to 63. [code] | required |
| 1 | Pivot x | Switch: `4u/3` in float (see Switch build). Steam: whole number, `trunc(4x/3)`. [code] | empty: keep saved pivot |
| 2 | Pivot y | Switch: float formula in Switch build. Steam: whole number, `trunc(4y/3)`. [code] | empty: keep saved pivot |
| 3 | Angle | Rotation angle. Steam converts it and inverts its sign. [code] | empty: keep saved angle |

Example: `_STPV(6,459,178,);` (scene 5, statement 242) puts slot 6's pivot at (459, 178) and keeps its angle. On Switch the stored x is 612.0 and y is 236.897064 (float). [data]

## Using it

- The statement returns zero at once. It installs no wait and plays no audio. [code]
- An omitted pivot coordinate keeps the saved value. An omitted angle keeps the saved angle. [code]
- On Steam, the pivot is stored as whole numbers, so a fraction of a unit is lost. [code]
- Stock Steam does not apply the Switch size reduction to the pivot (see Switch build). Pivots on images with a registry selector of 1 to 3 may be off by the reduction factor on Steam. [inferred]
- Six corpus calls omit x. All six address base images with selector 0, and their Switch result depends on a variant-origin term whose meaning is unknown. [data]
- The corpus uses this command 733 times. STCH then STPV then STZ4 occurs 409 times, and STEC then STPV then STZ4 occurs 90 times. Mahoyo uses it 1661 times. [data]

## Switch build

[code] Dispatch at T `0x78ffc-0x79004` calls `0x63780`. Operand 0 selects the slot. Operands 1 and 2 replace the pivot x and y when supplied. Operand 3 supplies an auxiliary angle when supplied (`0x63890-0x63924`, `0x63c90-0x63ed8`, `0x641dc-0x641ec`). The handler uses signed-halfword slot indexing. A normal unsigned 0 to 39 guard was not found on the inspected path (`0x638ac-0x638bc`, `0x63aac-0x63ab8`).

[code] Explicit pivot values are floats, not truncated integers:

- x = `((sxth(u) × 1.875) / 0.46875) × 1/3`, which equals `4u/3`. Order of the f32 operations at `0x638a8-0x63924`.
- y = `(((sxth(v) × 1.875) × 576) / 272) × 362 / 1080`, at `0x63c90-0x63ef4`.

[code] Reduction: the image record's reduction factor `r_self` comes from `[0x3515b0] + 0x48 × selector + 0x46`. It is 1/2, 1/4 or 1/8 for registry selectors 1, 2 and 3, and 1 otherwise. It multiplies each explicit component between the `4u` step and the final scale (`0x638d8-0x6390c` for x, `0x63ce8-0x63ed4` for y).

[code] Saved pivot fields are floats at `+0x374` and `+0x414`, plus `slot × 4`. The setter at `0x33e90` copies them into the live slot at `+0x64` and `+0x68` (`0x63f98-0x63fb0`). Tail code updates the stage snapshot and the negative pivot halfwords at `slot × 0x12 + 0x16d6` and `+0x16d8` (`0x641f0-0x64248`). Return is 0 (`0x6420c-0x64250`).

[code] Variant origin: when x or y is omitted, the Switch code adjusts by a delta from a compare against `0x4cf9ec` and `0x59d8` (`0x638bc-0x63910`, `0x63aac-0x63f94`). The delta is unknown.

[inferred] The pivot changes later scaling and rotation of the sprite. The effect is not immediate, and it makes no sound.

## Steam build

[code] Opcode `0x250`, handler S `0x140102b00`, registered at S `0x1401067ff`. The handler pops four values, in this order: the slot, pivot x, pivot y and the angle (S `0x140102b16`, `0x140102b25`, `0x140102b34`, `0x140102b43`). The compiler recipe takes four fields: slot 0, and the retain value `0x80000000` for each other field (H `_STPV:0`). The handler accepts slots 0 to 63, using an unsigned check (S `0x140102b47`, `0x140102b4a`). A pivot x, pivot y or angle equal to `0x80000000` keeps its saved value (S `0x140102b9f`, `0x140102bcd`, `0x140102bf9`).

[code] Explicit pivot x and y are converted by integer arithmetic to whole numbers, `trunc(4x/3)` and `trunc(4y/3)`. Missing fields keep `+0x7c` and `+0x80`. The optional angle is converted and its sign is inverted. A missing angle keeps `+0x94` (`0x140102b47-0x140102c4a`). The handler writes pivot `+0x7c` and `+0x80`, angle `+0x94`, sets the dirty and update flags, and returns 0 (`0x140102c4a-0x140102c70`).

[code] Sync reads the pivot at `0x140149d05-0x140149d73` and the rotation at `0x140149f16-0x140149fa4`.

[code] Pivot placement: Switch's setter stores the pivot floats at live `+0x64` and `+0x68`. It does not move the slot. The pivot lands on the saved position, and the image moves around it. Steam draws `getter + scale × rect` (S `0x1400749e0`). The getter S `0x14006efd0` sums the layers at `+0x48`, `+0x58`, `+0x68` and `+0x78`. The rect starts at `+0xf0 = −pivot` (S `0x140078c00`). A pivot setter at S `0x1400745e0` re-places the node so the getter does not move.

[code] Consequence on Steam: a pivot away from the image origin draws the image (pivot − origin) away from its place, at any zoom. [inferred] The corpus uses `CC` as the anchor for every `_STCH` (58,897 calls, plus 271 more), where the anchor equals the origin. Other anchors would not match.

[data] Mahoyo's Steam scripts use the matching opcode 1661 times.

## Differences

[code] Switch derives coordinates partly from image type and variant metadata. It saves floats and negative halfwords (T `0x638bc-0x63924`, `0x64230-0x64248`). Steam uses its own whole-number conversion and stores dwords (S `0x140102b9f-0x140102c66`).


[inferred] Stock Steam's integer pivot can differ from Switch's float pivot by a fraction of a unit, because of truncation. Identical operands do not give identical pivots for paired or variant images.


## Usage

[data] Reduction selector at the 733 sites, resolved from each slot's most recent `_STCH` or `_SCH2`: 709 use selector 0, 18 use selector 1, 4 use selector 2, and 2 use selector 3. All nonzero-selector sites carry explicit x and y.

[data] The six calls that omit x are in `scr0202` (five) and `scr0147` (one). All six use selector-0 base images.

## Unverified

- Variant-origin delta used when x or y is omitted: the effect of the compare at `0x4cf9ec` and `0x59d8` is unknown on Steam.
- Image-type and variant scaling factors on Switch need tracing of the calculation branches. Exact factors are not assumed.
- Optional-angle equivalence on Steam, including the sign inversion, is not checked against Switch in a rotated and scaled case.
- Invalid-slot handling: the Switch path uses signed-halfword indexing and no unsigned guard was found.
- Fresh creates still fall back to Steam's integer origin rather than Switch's registry float origin for the same image. [inferred]
- A non-uniform scale with rotation has not been compared with Switch.
