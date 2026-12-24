# RDAS

`_RDAS` offers the player a next-scene choice on a scene they have already completed. On Switch the prompt is a system message window that opens over the scene. A Yes answer skips to the end of the scene, and the next scene plays. The stock Steam build has no opcode for this command, so a Steam script that uses it needs a patched executable.

Source spelling: `_RDAS(486)`.

## Operands

| Position | Meaning | Allowed values and default |
|---|---|---|
| 0 | Completion ID (the flowchart node) | 0 to 575. Missing or out of range, the command offers nothing. [code] |

## Using it

- [data] 530 source uses; 122 early. `dump/scr0001.txt:17` is `_RDAS(486)`. `dump/scr0002.txt:11` is `_RDAS(485)`. `dump/scr0003.txt` begins with `_RDAS(485)`. `dump/scr0004.txt` contains `_RDAS(1)`, which checks completion ID 1.
- [code] Nothing is offered while the Gallery menu is in mode 2 (a Gallery replay). This is the Switch check.
- [code] Nothing is offered for current rows 495 to 519, or while the Switch configuration halfword is zero. That halfword is a Config item whose name and default are not known.
- [code] Nothing is offered during a movie.
- [code] On Switch, the offer is made only when the completion bit for the ID is set.
- [knife] With "auto skip read scenes" on and the node finished, knife asks to go to the next scene.

## Switch build

T addresses are offsets in the Switch module `main.bin`.

[code] Dispatch at T `0x78cd4` runs these checks in order.

- Mode: the routine at `0x5148` returns true when the dword at file offset `0x3592f0` equals 2. Dispatch declines at `0x78cd8` when it is true. The value comes from the Gallery menu.
- Row gate: the routine at `0x43690` returns true only for a current row outside 495 to 519 with the configuration halfword nonzero. The row is the halfword at `0x542ecc`. The configuration halfword is at `[0x35a5e0+0x5e]`.
- Operand and completion: operand 0 is read (absent, it is treated as -1). The completion test at `0x8f7b0` reads bit `id & 15` of the persistent word `0x12c + (id >> 4)`, and fails for an ID above 575.
- Movie: the halfword at `0xe05e58` must be zero. A movie start sets it to 1, and several paths clear it.

[code] When the checks pass, dispatch raises the transition speed (`0x3c5f0`) and polls it (`0x3c6f0`). It yields at `0x7cd78` until the prompt window mode is 0. The helper at `0x8fa50` then runs. [inferred] The helper checks the pending byte at `0x5b060`, the movie halfword, the row gate, the operand and the completion bit again. It then calls `0x436d0(1)`, which sets control word `0x9e63c8`.

[inferred] The meaning of the pending byte and the visible or audio effect of control word `0x9e63c8` are not established. The prompt window closes before the handler completes, so this is not a barrier before the prompt.

### Prompt window

[code] The renderer at `0x3c620` to `0x3c6d8` draws the system-message window. It is not a full-screen white fade.

- The window is a scale animation on the prompt frame. [inferred] It is not an alpha fade.
- Setter `0x3c5b0` stores a level from 1 to 3, mode 1 and progress 0. A level below 1 stops it.
- A state machine at `0x3fb0c` to `0x3fb88` advances progress by 0.04 per engine tick, or by 0.1 when the frame flag returns above 1. Progress above 3.0 moves to mode 2, and progress below 0 clears the window.
- Timing: 25 ticks per stage at 60 Hz is 417 ms. With the speed raise, opening plus closing is about 51 ticks, 850 ms.

## Steam build

S addresses are virtual addresses in the stock Steam `WoH.exe`.

[inferred] The stock build has no RDAS opcode. The nearest opcode is `0x122`, a skip-target primitive. It sets a skip target and returns with no wait. It does not query the completion bank.

[data] Mahoyo has four `0x122` calls. `raw/d_8.chs@0x23314` follows target offset 0x23360 and numeric operand 0x7f. These are native skip primitives, not a dedicated RDAS.

## Differences

[inferred] The Switch checks are the Gallery mode, the row gate, completion and the movie halfword. Steam has no matching checks, so a Steam script cannot reproduce the completion-gated offer with stock opcodes.

[inferred] Switch completion bits do not establish Mahoyo instruction read marks. Skip-to-read decisions on Steam therefore need Mahoyo's read state, not the completion bit.

## Mahoyo Switch

- [knife] Knife reports that its Witch on the Holy Night build does not implement `_RDAS`.

## Unverified

- [inferred] The prompt window level (1 to 3) and its on-screen size depend on whatever opens the system message. Capture the level byte at `0x9e53b8` on a Switch build before choosing a level.
- [inferred] Whether the Switch prompt dims its backdrop has not been measured.
- [inferred] The name and factory default of the configuration halfword (`[0x35a5e0+0x5e]`) are not known.
- [inferred] The meaning of the pending byte at `0x5b060` and of control word `0x9e63c8` is unresolved.
- [inferred] Steam has no checked equivalent of the completion-gated skip. The `0x122` primitive does not query completion.
- [inferred] The mode check, the row gate and the completion test were read with the disassembler. The prompt window renderer and the helper at `0x8fa50` were read in part only.
- [inferred] First-visit and completed-scene replay behaviour, with the same skip input, has not been compared on a Switch build.
