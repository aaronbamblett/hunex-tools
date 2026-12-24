# STTR

Assigns a transition mask to a sprite slot. The mask is a grey pattern that decides which parts of the layer show, so a later opacity change (such as `_STGS`) becomes a wipe or a radial reveal instead of a plain fade. On its own it changes nothing visible. The stock Steam opcode `0x25b` exists, but stock Steam accepts only 15 mask resources, so most Tsukihime rule numbers do not resolve there.

Source spelling: `_STTR(3,26)`.

## Operands

| Position | Meaning | Values and notes | Default |
|---|---|---|---|
| 0 | Slot | 0 to 39 on Switch. The Steam handler accepts 0 to 63. [code] | 0 |
| 1 | Mask resource | Positive n selects mask n. Zero or negative clears the mask. On Switch the stored index is n − 1. [code] | 0 |
| 2 | Mode | Packed into the upper four bits of the saved halfword on Switch. Authored values are 0 (108 uses), 1 (2) and 2 (1). [code] [data] | 0 |
| 3 | Parameter | Not read on Switch. Steam stores it as a parameter, default 256. [code] | 256 on Steam |

Example: `_STTR(3,26);` (`scr0049`, statement 63) sets slot 3 to mask 26, a horizontal wipe. The next `_STGS` on slot 3 then runs as a masked fade.

## Using it

- The statement returns zero and installs no wait. The mask takes effect when a later opacity change runs on that slot. [code]
- Mask numbers above 14 do not resolve on stock Steam. Steam's lookup accepts indices 0 to 14 only, and any other index gives no mask. Of the corpus calls, 53 use values above 14. [code] [data]
- Rule masks 26 (horizontal) and 17 (radial) are the two verified wipes. [data]
- The fade-in and fade-out install on Steam refuses a layer at full opacity, so an unmodified Steam build does not run a masked fade of a fully visible layer. [code]
- On Steam, a blank start for the masked tween runs from 0 to 0, so the layer vanishes in one frame. [code]

## Switch build

[code] The inline dispatch at T `0x79a50-0x79ac0`, with continuation `0x7a29c-0x7a32c`, handles STTR. It skips the operation while either of two mode or status halfwords is set (`0x79a50-0x79a6c`).

[code] Positive resource n stores `(n-1) | (mode << 12)`. Zero or negative stores −1 (`0x7a2c4-0x7a2f0`).

[code] The statement writes the saved mask field at `+0x8ec + 2 × slot`, updates the live field at `+0x118` for an active slot, and requests resource n − 1 through T `0x4c400` (`0x7a2f4-0x7a328`). The resource helper caches the index and opens or clears the mask carrier at `0x1c0c` (`0x4c408-0x4c494`).

[code] Dispatch continues at `0x76730` with no completion wait (`0x7a32c`).

[inferred] The effect is a mask for later opacity and transition rendering, not an immediate fade or an audio action. The full meaning of the mode nibble is not traced.

### Mahoyo Switch

[knife] Knife reads Mahoyo's STTR as taking a soft-edge width as a fourth argument, default 64, with 25 and 45 used in its scripts. Tsukihime's Switch fixes that width at 128. [knife]

## Steam build

[code] Opcode `0x25b`, handler S `0x140103af0`, registered at `0x1401068df-0x1401068ed`. The compiler recipe takes four fields with defaults 0, 0, 0 and 256. The handler accepts slots 0 to 63. It stores the raw resource, mode and parameter at `+0x3c`, `+0x40` and `+0x44` of the command slot, sets the dirty and update flags, and returns 0 (`0x140103b3f-0x140103bb1`).

[code] The sync resolves the resource through S `0x1400a11b0`. Only indices 0 to 14 are accepted. Negative values and values of 15 or more return null (`0x1400a11b0-0x1400a11ca`; caller `0x14014a069-0x14014a0d7`). The table is pointer table `0x1405805e0`. A null or missing resource takes the no-installed-mask branch (`0x14014a153-0x14014a1d2`).

[code] Opacity rendering uses the mask and parameter through S `0x140091450` and S `0x140075280`. No STTR wait task is created.

[code] Stock shaders 134 and 135 build the mask UV from the screen position (`vPos`), not from the capture texcoord.

[code] The stock mask set holds 14 grey 8-bit CBG masks (an uncompressed grey image format) at 1920x1080 in `data00010.hfa`. [data]

[code] Masked fade install check: S `0x14014a158` (`cmp edi,0x10000; jae`) refuses a layer at full opacity (`0x10000`), so the masked fade never installs for it. [code]

[code] Masked tween start: when the slot record's `+0x110` is `0x80000000` (blank start), the pair at S `0x14014b259` shifts it to start 0. The tween then runs from 0 to 0, and the layer vanishes in one frame. [code]

[data] Mahoyo's Steam scripts use the matching opcode 26 times.

## Differences

[code] Switch stores resource n as n − 1 and packs the mode into a halfword. Steam stores the raw n and looks it up in its own 15-entry table (T `0x7a2e0-0x7a328`; S `0x140103b99`, `0x1400a11b0`).

[data] Survey of 111 matched statements: 65 positive (64 regular, plus one repaired malformed spelling), 41 at −1 and 5 at 0. Of the positive calls, 54 have values above 14, up to 47: 53 regular calls and the malformed `_STTR,0,26);` in `scr0456.txt`.

[inferred] Those 54 calls cannot resolve their intended mask on stock Steam. Compilation still succeeds, so the mismatch shows only in play.

[code] Source masks: all 49 Switch masks are one-texture BC4 (a compressed grey format, `0x1d01`), 1280x720. The Switch archive holds them as `RULE_01` to `RULE_49`, after the `MASK_TOP` entry. [data]

[data] Rule 26 is a horizontal wipe: its eight column bands rise from 11 to 243. Rule 17 is radial: its eight row bands run 165, 138, 115, 100, 100, 115, 138, 165. Both were measured from the built mask assets.

## Usage

[data] 111 matched statements in the corpus (see Differences). Common adjacency: `_FADS` then `_STTR` then `_STGS` (31 times), and `_STCF` then `_STTR` then `_STCC` (15 times). Example: `_STTR(3,26);` (`scr0049`, statement 63), after STMA and before STGS.

## Unverified

- Mask resources other than 26 and 17 are not verified against Switch. Their resource identity has not been checked.
- Mode values 1 and 2 are not verified in game. The full meaning of the mode nibble is not traced.
- Missing-resource fallback appearance, and whether parameter 256 matches Switch in every case, are not verified. [knife] Knife reads Tsukihime's soft edge as fixed at 128, while our Steam default is 256. The Steam meaning of that parameter is not traced.
- Removal during a fade (`_STTR(slot,0)` before the fade ends) has been checked only for a completed fade.
- The Switch resource-to-archive link (selector 3, T `0xa7da4-0xa7dbc`) is only partly traced. [inferred]
