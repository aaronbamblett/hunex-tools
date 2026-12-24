# STEC

Tints a sprite slot, or sets a colour effect on it, by a preset number. Preset 1 with an RGB value fills the sprite's colour with that value and keeps its alpha. Presets 2 to 82 run per-channel tone and effect maps from the Switch preset table. A preset of 0 resets the slot. The Tsukihime scripts call it straight after `STCH` creates the slot, so the tint applies from the sprite's first frame. Stock Steam opcode `0x253` exists, but stock Steam does not reproduce the Switch preset records for presets 2 to 82, so those need a patched executable to match Switch. [inferred]

Source spelling: `_STEC(12,48)`.

## Operands

| Position | Meaning | Values and notes | Default |
|---|---|---|---|
| 0 | Slot | 0 to 39 on Switch. The Steam handler accepts 0 to 63. [code] | −1 on Switch: the statement exits. [code] |
| 1 | Preset | 0 resets. 1 is an explicit colour and needs operand 2. 2 to 82 are table presets. 4 is stored as 4 and has no effect of its own in the handler (see Switch build). [code] | 0 |
| 2 | Colour | Hex `0xRRGGBB`, read only with preset 1. [code] | empty |

Example: `_STEC(35,1,0xFF8913);` (`scr0360`, statement 750, counting from 0) fills slot 35 with colour `0xFF8913` and keeps its alpha.

## Using it

- The statement returns zero at once. It installs no wait and requests no audio, on either build. [code]
- Preset 1 must come with its RGB value, which is read from operand 2 only for preset 1. [code]
- With a Switch preset, the change applies to later sprite colour and effect rendering. [inferred]
- Reset (preset 0): each of its 7 corpus uses follows a fresh create of the same slot in the next statement, so no corpus frame shows the slot tinted before the reset. [data] Reset is therefore not observable at any corpus site. [inferred]
- The Tsukihime scripts use it 12,900 times, with 83 distinct numeric presets. The most used are presets 1 (3,626 uses), 2 (1,338) and 3 (502). Mahoyo's scripts use it 15,441 times. [data]
- Of the 3,626 preset 1 uses, 1,439 have variant operands 9 and 10, 727 have a clip link in operand 11, and 344 have both. 2,289 are created below opacity 255. [data]
- Presets 10 to 76 and 82 are record-driven on Switch, so the stock Steam build does not tint them the same way. [inferred]

## Switch build

### Dispatch and presets

[code] T dispatch `0x79a24-0x79a34` calls `0x3e10`. Operand 0 selects the slot. An absent slot (−1) exits.

[code] Presets 10 to 76 store their number at saved `+0x1404 + slot*2` and reset the associated colour state to white (T `0x3ec4-0x3f1c`). Other presets up to 82 dispatch through the byte table at T `0x219986` (`0x3f38-0x3f58`). One branch resets the preset to 0. One stores 4. One parses operand 2 as a hex colour and installs preset 1 (`0x3f5c-0x3ffc`).

[inferred] Preset 4 is probably an inversion. The handler itself only stores the value 4.

[code] Preset parameter records are 0x50 bytes at T `0x2199dc`, read by `0x4000`. Live colour records are set through T `0x3b70` and `0x3de0`. The live colour record starts at slot `+0x1cc` (`0x3ef4-0x3f1c`, `0x3fc8-0x3fe4`). The handler returns zero, and dispatch continues with no wait (`0x3ea0-0x3eb4`, `0x79a34`).

### Explicit colour (preset 1)

[code] `_STEC(slot,1,0xRRGGBB)` parses the hex value, stores preset 1 at `+0x1404 + slot*2`, and installs the colour as the multiply half of the live colour record. The add half is 0 and the duration is 0 (T `0x3f70-0x3fe4`, setter `0x3b70`).

[code] Record 1 (T `0x2199dc + 80`) has all effects disabled (−9) and kind 2.0. Kind 2 returns 1 from the pre-alter setup (T `0x9d8a0`, `0x9db48-0x9db5c`). Kind 3 returns 2, and kinds 0 and 1 return 0.

[inferred] The fill draws every pixel with the colour and keeps the texture alpha. The pre-alter shader replaces the sampled RGB with `255 × c4[0x40..0x48]` (the shader's constant block), skips the grey step, and keeps the alpha. The block initialiser `0xd2898` sets `+0x40..+0x4c` to 1.0.

### Tone and effects

[code] Each channel has a gamma value P, a low and high range, and two ordered effects. The sentinel −9 keeps the default. With k = 0.45454543828964233 the ordinary tone is `low + (high − low) × t^(k/P)`. P = 0 gives zero tone. Effects compose without intermediate byte rounding. The output clamps to 0 to 255 and rounds to the nearest integer.

[code] For effect channel e and normalised alpha a, with v the current value:

- Selector 2: `v + a × (e − v)`.
- Selector 3: `min(255, v + a × e)`.
- Selector 5: `v + a × (v × e / 255 − v)`.
- Selector 8: 0 when `v ≤ 3`, otherwise `min(255, 255 × v / (255 − a × e))`.
- Selector 17: `v + a × e × (1 − v / 255)`.
- Selector 18: interpolates towards the overlay. It gives `2 × v × e / 255` below 128 and `255 − 2 × (255 − v) × (1 − e / 255)` otherwise.
- Selector −9 leaves v unchanged.

[code] These branches come from the decoded pre-alter shader (`nexl_nxshader_pre_alter`, shader 44). Preset 82 (kind 3) keeps zero on G and B before the range offset. R keeps its minimum.

[code] Kind-1 records first compute `u_c = 255 × D(x_c)^k`, then `Y = (54 u_R + 183 u_G + 19 u_B) / 256`. Channel gamma `Y^(1/P)` and the effects follow.

[code] The SNX step runs at the shader's final merge, after every colour path including the fill: `v + 255 × (c4[0xac] − 1)`, clamp to 0 to 255, then the `c4[0xa8]` stretch (decoded SPIR-V, the shader's intermediate form, block `%1409`).

[code] Default shader (`nexl_nxshader_default`): `alpha = S.a × c4[0x4c]`, and `RGB = (c4[0xa4] != 0 ? 1 : S) × c4[0x40..0x48]`. It has no add term.

### Mahoyo Switch

[code] The Mahoyo handler (W `0x8e30`) is reached through the main dispatcher at W `0x5a1f4`. Its first step reads operand 0. The rest of its body is not traced, so Mahoyo's preset behaviour is unverified.

## Steam build

[code] Opcode `0x253`, handler S `0x140102e00`, registered at `0x140106837-0x140106845`. The compiler recipe takes three fields with zero defaults (H `_STEC:0`). The handler accepts slots 0 to 63, stores the raw operand 1 as a dword at `+0x48`, and unpacks operand 2 into RGB bytes at `+0x54`, `+0x58` and `+0x5c`. It returns 0 and allocates no wait task.

[code] The Steam handler does no preset-number translation and does not check the Switch range. The Steam consumer keeps a guard for presets 1 to 82.

[code] Consumer: the loader at S `0x14008f237-0x14008f267` admits source descriptor formats 1 and 2. Its lookup works on unpacked four-byte B, G, R, A pixels with a row stride, keeps alpha, and does raw byte lookups with no sRGB decoding (S `0x1400a3140-0x1400a3176`). Compressed BC7 blocks do not enter this loop directly.

[inferred] To sample sRGB sources through this loop, the lookup table has to fold in the sRGB decode: `D(x) = x / 12.92` for `x ≤ 0.04045`, otherwise `((x + 0.055) / 1.055)^2.4`, with `t = D(i/255)`. One Switch image is BC7 sRGB, so this applies to it. Linear UNORM sources would need `t = i/255`.

[code] Stock grey index: `floor((161R + 548G + 56B + 382.5) / 765)` (S `0x1400a3310-0x1400a3340`). Its weights and conversion order differ from Switch's kind-1 grey.

[code] Mode 1 on Steam: the consumer maps preset 1 through dispatch byte 0 to mode `0x400` (S `0x1400a2dce`). It fills every pixel with the constant colour and keeps alpha (`0x1400a35c5-0x1400a361c`). When SNX2 or SNX3 is set, the constant also runs through table `0x410` (`0x1400a36b0-0x1400a370c`), table `0x401` (`0x1400a370e-0x1400a376a`) or both `0x411` (`0x1400a363b-0x1400a36a9`).

[inferred] Both engines fill the image's RGB with one colour and keep its alpha. Mode 1 is not a multiply of the image.

## Differences

[inferred] Display: a fill of byte c shows on Switch as `255 × E((c/255)^2.2)`, where E is the sRGB encode, the inverse of D. Stock Steam shows c. Examples: 0x13 shows as 11 on Switch and 19 on Steam, 0x4C as 75 against 76, and 0x89 as 138 against 137. These are fitted values.

[inferred] SNX order: if the white pre-alter fill passes through SNX before the composite multiplies by the colour, Switch gives `g(1) × c/255` in `u`. Stock Steam gives `g(c)`. The difference is a few levels in the bright channels, and it has not been measured on stock Steam.

## Unverified

- Explicit RGB mode 1 on Steam uses the same constant-colour maths as Switch, apart from the display and SNX differences above.
- The complete mapping of every source format to a Steam descriptor, and a corpus-wide census of source colour spaces, are not established.
- Where the Switch composite takes its multiply colour for this draw is not traced. T `0x37954-0x37974` reads the add half of `0x3c50`'s output, and the multiply operands come from the stack at `0x3785c`.
- Display conversion: the output function for presets is fitted to Switch, not derived from the decoded code.
- Mahoyo's preset handling is not traced beyond its first operand read.
