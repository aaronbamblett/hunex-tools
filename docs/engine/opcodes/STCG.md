# STCG

Records that an image has been seen, so the CG Gallery (the menu of event illustrations) can unlock it. It draws nothing and plays no sound. The script gives one image name. Stock Steam opcode `0x228` exists, but the stock Steam handler ignores any name that does not start with `img`.

Source spelling: `_STCG(img0597)`.

## Operands

| Position | Meaning | Values and notes | Default |
|---|---|---|---|
| 0 | Image name | The registry name of one image. On Steam it must start with `img`. [code] | required |

## Using it

- The statement returns at once and installs no wait. [code]
- On Steam, a name that does not start with `img` is ignored and the statement does nothing. [code]
- The corpus uses this command 39 times, all in scr0002, as one consecutive run. Example: `_STCG(img0597);` (scene 2, statement 88), after `_TOMW` and before another `_STCG`. [data]
- Mahoyo's Steam scripts use the matching opcode 3 times. [data]

## Switch build

[code] The inline handler at T `0x79ac4` is reached from dispatch table `0x23562a`, entry 4. Its only operand is an image name. The name is looked up against the 23,000-name registry through `0x56d40`, and the result goes to `0x76420` (`0x79b1c-0x79b44`).

[code] That helper resolves variant and base names where registry metadata bit 8 requires it (`0x76430-0x76494`). It maps extended ids through a tree (`0x76498-0x764f4`).

[code] For final ids from 0 to 3199, the handler ORs bit `id & 7` into the image-seen bitset. The bitset pointer is loaded from T `0x351830` (`0x764f8-0x76524`).

[code] The statement returns without a pending wait, and dispatch continues at `0x76730` (`0x76528-0x76534`, `0x79b48`).

[inferred] This is gallery bookkeeping only. It does not draw a sprite or play sound. Whether the gallery shows an image also depends on how the bitset is read and saved.

[knife] The gallery counts an image as seen when it, or one of its script aliases, was shown. Sprite aliases match any size letter at position 4. Knife's gallery reads the seen bits this way. Our trace does not cover the gallery read.

## Steam build

[code] Opcode `0x228`, handler at S `0x140100560`, registered at S `0x140106742`. It pops one value, the image or symbol name (H `_STCG:0`).

[code] The handler converts the name to UTF-16 (code page 932, or 65001 when the call at S `0x140111f80` returns nonzero, S `0x1401005aa` to `0x1401005bc`). It then compares the first three characters with `img` (S `0x140226d18`, `0x140100676` to `0x14010069b`). A mismatch jumps straight to cleanup at `0x1401007a4`. So a name that does not start with `img` is never registered.

[code] On a match, the handler appends `.mzp` (S `0x14026bb08`) without checking for an existing extension, converts the result to UTF-8 (code page 65001), and calls `0x140038310` on a manager at VM (the script interpreter) `+0x10`, then `+0xc8` (`0x1401006a1` to `0x140100790`). It returns 0 on every path (`0x1401007f6` to `0x140100825`).

[code] Neither path installs a script wait (S `0x140100560-0x140100825`).

[code] The manager `0x140038310` first checks for an existing filename through `0x140038480`. It then appends a hash and string pair to a growable list of 16-byte entries at `+0x38`, and increments `+0x30`.

## Gallery data

[data] Switch: the gallery entry table is at T `0x32e248` (458 entries of 32 bytes, with the group word at `+8`). The alias table is at T `0x331b88` (105 records).

## Differences

[code] Stock Steam accepts only names that start with `img`. Switch accepts any registry name, including variant names (`0x76430-0x76494`). [code]

[inferred] Steam's manager records a filename, but the stock code does not establish Switch's variant or base-id aliasing, the gallery's group gate, or the saved form of the seen bits. Those need runtime checks.

## Unverified

- The group gate: every entry shown so far is in group 0, so no `_RDST` gate id has been tested. [inferred]
- Persistence: a clean exit and relaunch keeps the prologue's entries. A slot save and load is not separately checked. [inferred]
- The Steam manager's on-disk format is not traced (S `0x140038310`), and the Switch bitset is not read back on Steam. [inferred]
- The gate for a group other than 0 has not been run on Switch.
