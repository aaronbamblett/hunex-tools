# SACL

Keeps a sprite still while the scene's shared displacement (the shake or movement of the scene) runs. On Switch, a sprite with a clip parent is also placed at absolute coordinates instead of relative to the top-left corner of its clip window [code]. Knife also reports that the sprite is not clipped [knife]. Stock Steam opcode `0x25a` exists. Its exact effect on Steam has not been compared with Switch in game.

Source spelling: `_SACL(29,1)`.

## Operands

| Position | Meaning | Values and notes | Default |
|---|---|---|---|
| 0 | Slot | Switch has no bounds check. The Steam opcode accepts 0 to 63. [code] | 0 |
| 1 | Flag | Nonzero sets the lock. Zero or absent clears it. [code] | 0 (clear) |

Example: `_SACL(29,1);` (scene 17, statement 1223) locks slot 29.

## Using it

- The statement returns zero at once. It installs no wait and plays no audio. [code]
- The corpus uses this command 450 times, 43 of them in scr0001 to scr0123. In every corpus call, operand 1 is 1. [data]
- The corpus neighbours are `_STZ4`, `_STRT`, `_SACL`, `_STCH` and `_STEC`. [data]
- Mahoyo uses the matching opcode 412 times. These are static counts, not reachability. [data]

## Switch build

[code] The handler at T `0x7974c-0x797b4` reads the slot (default 0) and a flag (default false). For any nonzero flag it sets bit `0x40` in saved state `+0x54 + slot`. The block at `0x79bb4-0x79bc0` clears that bit for zero or an absent flag. The block has no explicit bounds check.

[code] The draw at T `0x86394-0x8642c` handles a layer with a clip parent. Normally that layer is placed relative to the top-left corner of the clip window. When bit 6 is set, that offset is skipped, so the layer's position is absolute. Dispatch then continues directly, with no wait and no audio.

[inferred] The bit locks the sprite against an inherited or global displacement. The producer of that displacement is not identified.

## Steam build

[code] Opcode `0x25a`, handler S `0x140103a40`. It accepts slots 0 to 63, normalises operand 1 to a boolean, stores the flag at slot `+0xac`, and marks the transform dirty. It returns 0.

[code] Sync at S `0x14014a282-0x14014a2b4` calls S `0x140078a10`, which stores the inverse flag at node `+0x1b8`.

[code] Position calculation at S `0x14007238c-0x140072442` adds a referenced object's displacement when that inverse flag is true.

[code] The compiler recipe takes two fields.

## Differences

[code] Switch stores a saved bit. Steam uses a dirty request and an inverse renderer flag. Steam accepts more slot ids (T `0x79790`; S `0x140103a6b`, `0x140078a10`).

[data] All 450 corpus calls set operand 1 to 1. The corpus never clears the lock, so an explicit unlock has not been exercised.

[inferred] Matching boolean behaviour does not prove that effect layering or the inherited displacement match.

## Unverified

- Which displacement is excluded: the global shake or the parent. [inferred]
- [knife] Knife reads SACL as also meaning the sprite is not clipped by its parent. This has not been checked on either build. Knife describes the Japanese Switch build, which may differ.
- Persistence across save and load, and the reset defaults. [inferred]
- Steam motion with the lock set has not been compared with Switch in game (S `0x14007238c`).
