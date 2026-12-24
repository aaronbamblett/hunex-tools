# ATSV

`_ATSV` writes an autosave checkpoint. The dispatcher itself shows no visible or audible effect. Scripts usually call it near the start of a scene, after the read marks and effect clears. A common order is `_RDED`, then `_ATSV(1)`, then the choice.

The stock Steam opcode is `0x10e`.

Source spelling: `_ATSV()`.

## Operands

| Position | Meaning | Allowed values and default |
|---|---|---|
| 0 | Mode (flags) | Optional. Absent means 2. The low two bits give the mode. Bit 2 (4) suppresses the scene point. Bit 3 (8) makes the command do nothing. The corpus uses only absent, 1 and 8. [code] [data] [knife] |

## Using it

- `_ATSV();` (absent, mode 2) writes an autosave checkpoint. [code]
- The command also pushes a scene point, the entry the "previous scene" function returns to, unless bit 2 is set. [knife]
- `_ATSV(1);` writes the checkpoint and keeps the last message's text in its scene point, so a later "previous scene" jump shows that message again. [knife]
- `_ATSV(8);` does nothing on Switch: bit 3 returns to ordinary dispatch before any save work (T `0x76868`). On Steam, mode 8 finishes without saving. [code]
- A save can fail on Steam and show a native error dialog. Yes continues; No or closing the dialog aborts. See Differences. [code]
- Corpus counts: 398 uses, 98 of them early in a scene. Forms: 313 absent, 83 mode 1 and two mode 8. [data]

## Switch build

T addresses are offsets in the Switch module `main.bin`.

[code] The dispatcher is at T `0x76834` to `0x768e8`. The absent form (operand list empty) takes mode 2. With an operand, the mode is the low two bits of the operand (T `0x76888` to `0x76894`). Bit 3 returns to ordinary dispatch at T `0x76868` (`tbnz` on bit 3). Mode 1 calls the handler at T `0x5b170`.

[code] Before the save work, the dispatcher reads and clears the halfword at `0xe05e58` through `0x3515d8`, calls `0x5db90` conditionally, and calls `0x40140(0)`. It then runs mode-dependent save work through `0x5a9c0` (T `0x79024`, or `0x7ae4c` to `0x7ae5c`). The common tail continues or yields according to a saved halfword (`0x7b094` to `0x7b0c0`). Execution byte `0x1354e50` can instead send the entry to yield (T `0x76844` to `0x76850`).

[inferred] The purpose is a save checkpoint. The full asynchronous save lifecycle on Switch is not established here.

### Mahoyo Switch

[code] The Switch build of Witch on the Holy Night dispatches the same three-letter code at W `0x57604`, which calls W `0x36260`. The handler body has not been traced. [inferred] The code alone does not identify ATSV: `_WTSV` shares the last three letters and is not dispatched.

## Steam build

S addresses are virtual addresses in the stock Steam `WoH.exe`.

[code] Opcode `0x10e` has its handler at S `0x140108f70`. The handler snapshots the engine state, pops the mode (S `0x140109320` to `0x140109338`), installs a task at `VM+0x24e8` (S `0x140109430` to `0x140109440`) and returns 1. The hunex-chs recipe passes an integer operand through unchanged, or pushes mode 2 when the operand is absent. Mode 8 still runs the handler's own work before the task skips saving.

[code] The task's update at S `0x14014f300` waits for engine-state values at `+8` and `+0xc`. Mode 2 tests the flag at `0x140598044`. Other ordinary modes test `0x140598040`. Mode 8 finishes without saving (S `0x14014f318` to `0x14014f34c`). Otherwise the task starts the save job at `0x1400ddc40`, polls it (S `0x14014f39a` to `0x14014f3c4`), and may wait for the globals at `0x140598a40` and `0x140594c3c` to clear (S `0x14014f428` to `0x14014f445`).

[inferred] The save job packs the history entries with the DCFS packer at S `0x1400623e0`. It wraps them in the SDC writer at `0x14010bf70` and assembles a fixed 0x200-byte record with both blobs (S `0x1400df56f` to `0x1400df691`).

[data] Mahoyo has 182 `0x10e` calls. The one at `raw/1_0.chs@0x100` follows a push of 2.

## Differences

[inferred] The DCFS packer's self-check can reject its own output. The reference cursor sits `sizes[0]` bytes behind the write cursor, and the parser mirrors that offset (S `0x14006249d`). When an equal run is longer than `sizes[0]`, the decoder would copy from memory it has not written yet, and the packer then returns -1 (S `0x1400626b5`). In that case the save job fails and the player sees a native error dialog. No stock save has been seen to reach this condition.

[inferred] The native dialog offers Yes, which continues, and No or closing the window, which aborts. A failed save that reaches the frame loop may also set the quit flag, unless the player answers Yes (S `0x1400e6cfa`). Do not rely on autosave completing on every path.

[code] On Steam, the handler receives the original integer, and the native checks differ by mode. Identical spelling in Switch and Steam therefore does not prove equal semantics.

## Usage

See Using it for the counts and the example forms.

## Unverified

- [inferred] Whether ordinary saves on an unmodified `WoH.exe` reach the packer's overrun condition has not been tested. The condition depends on the history's run lengths, which this check did not measure.
- [inferred] Full Switch and Steam mode equivalence has not been checked. Mode 8 is the only mode whose "do nothing" behaviour was read in both builds.
- [inferred] Save completion across a scene change has not been checked on the stock build.
- [inferred] The Switch dispatcher's save steps listed above were read in part only.
