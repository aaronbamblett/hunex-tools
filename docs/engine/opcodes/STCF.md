# STCF

Waits until the chosen parts of a sprite slot have finished moving, scaling, rotating, fading or animating. The script does not continue until they are done. It changes no image and plays no sound. Use it after a `_STGS` that must finish before the next line. Stock Steam opcode `0x27f` exists.

Source spelling: `_STCF(0,8)`.

## Operands

| Position | Meaning | Values and notes | Default |
|---|---|---|---|
| 0 | Slot | 0 to 39. Any value outside the unsigned range selects all 40 slots, not an error. [code] | 0 |
| 1 | Component mask | Bit 1 movement, bit 2 uniform zoom, bit 4 rotation, bit 8 opacity, bit 0x10 region progress, bit 0x20 animation active and unpaused. Stored as a byte per selected slot on Switch. [code] | 0x3f (63) |
| 2 | Task flag | Not read on Switch. On Steam, zero sets the task flag `0x12201`. [code] | 1 on Steam |

Example: `_STCF(0,8);` (`scr0001`, statement 56) waits for the opacity of slot 0 to finish.

## Using it

- The statement waits only while a selected component is busy. An idle selection passes at once on Switch. [code]
- On Steam, an idle selection costs at least one frame. [code]
- Operand 2 has no effect on Switch. [code]
- A mask of 8 selects only opacity. [code]
- An out-of-range slot number selects every slot, so the wait covers all 40. [code]
- The corpus uses this command 5,179 times, 840 of them in scr0001 to scr0123. The most common pattern is `_STGS` then `_STCF` then `_STCC` (2,843 occurrences). [data]
- Mahoyo's Steam scripts use the matching opcode 4,261 times. [data]

## Switch build

[code] Dispatch at T `0x7cce8` calls `0x62d00`. The handler clears and rebuilds the selected-slot bitset, and sets the interpreter pending bit `0x20` (`0x62d68-0x62df4`). Operand 2 is not read (`0x62d00-0x62df4`).

[code] Pending processing at T `0x7d398-0x7d3e0` polls `0x33cb0`. Mask bits test these live counters:

- Bits 1, 2, 4 and 8 test positive movement, uniform zoom, rotation and opacity counters at live slot `+0x78`, `+0x7e`, `+0x84` and `+0x8a`.
- Bit `0x10` tests region progress at `+0x13c`.
- Bit `0x20` tests animation active and unpaused (`0x33cc0-0x33d8c`, `0x92e98`).

[code] The statement yields until every selected component is idle. Mask bytes are truncated to eight bits on Switch.

[inferred] The effect follows from the dispatcher and the pending poll, not from a rendering call (`0x7ccf0`, `0x33cb0`).

## Steam build

[code] Recipe opcode `0x27f`, handler S `0x140105360`, registered at `0x140106987-0x140106995`. Compiler defaults are slot 0, mask 63 and operand 2 = 1 (H `_STCF:0`). The handler pops all three values.

[code] It allocates a task and stores the slot and mask at task `+0x58` and `+0x5c`. It sets task `+0x60` to `0x12201` when operand 2 is zero, and to zero otherwise. It attaches the task to the VM at `+0x24e8`. It normally returns 1 (`0x1401053b9-0x14010545c`). When the global `0x1405aaee0` is set, it takes an immediate completion path and returns 0 (`0x140105423-0x14010544a`).

[code] The wait driver's first tick calls the start slot and then the wait-window build. It does not run the idle test on that tick. The idle test runs on later ticks, so an idle selection costs at least one frame (S `0x14007ed75-0x14007ed99`; `0x14015d850`; `0x14015d500-0x14015d5f8`).

[code] Update S `0x14015d500` polls `0x14015d610`. It matches command records by slot and class mask, and queries type 1 through `0x14008ce40`, type 2 through `0x14013ff90` and type 3 through `0x14015a7b0`. A busy record keeps the task pending (`0x14015d83d`). Type 2 has status-flag exceptions (`0x14015d739-0x14015d784`). The wait itself makes no drawing or audio call (`0x140105360-0x140105479`).

[code] Task state: the class poll handles only task state values 0 and 1. At S `0x14015d570`, `cmp eax,1` with `jne 0x14015d5af` returns pending (`0x80000001`) without scanning records when the value is 2. A task left in state 2 therefore never completes. [inferred] Whether the stock game reaches state 2 is not established.

[code] Vtable `0x1402847f8`, written by the constructor S `0x14015cf8d`, has these slots: `+0x0` = `0x14015cfe0`, `+0x8` = `0x14007ed60`, `+0x10` = `0x14015d500`, `+0x18` = `0x14015d850`, `+0x20` = `0x1400846d0`, `+0x28` = `0x14007eb20`.

## Differences

[code] Switch truncates the mask to eight bits and ignores operand 2. Steam keeps the full dword mask and uses operand 2 for task flags.

[code] Switch selects 40 slots. Steam's record system uses 64-slot state (S `0x1401052d3-0x1401052df`). The two differ for out-of-range operands as well as for default waits.

[code] Idle cost: on Steam an idle `_STCF` costs at least one frame. Switch completes it inside the dispatch (see Steam build).

[inferred] Equivalence of the two wait rules is not proven. Matching mask numbers do not show that Steam's command-record barrier equals Switch's counter and animation predicate (T `0x33cb0`; S `0x14015d610`).

## Unverified

- The task-flag meaning, the equivalence of every component class, are not resolved (T `0x33cb0`; S `0x14015d610`). [inferred]
- A wait with an out-of-range slot or a paused animation has not been compared with Switch in game. [inferred]
