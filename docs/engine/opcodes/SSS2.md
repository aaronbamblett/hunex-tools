# SSS2

SSS2 stops the sway started by SSW2 (category 3) on one slot, or on every slot when the slot is negative. It takes effect at once, with no fade and no wait. Scripts use `_SSS2(-1)` to end a sway on every slot.

Source spelling: `_SSS2(-1)`.

The Tsukihime Switch build uses this command. [code] Stock WoH.exe has no SSS2 opcode.

## Operands

| Position | Meaning | Unit or values | Default |
|---|---|---|---|
| 0 | Slot | 0 to 39; negative clears all 40 slots; above 39 does nothing | 0 |

## Using it

Example: `_SSS2(-1);` stops every slot's sway in the second bank.

Traps:

- [code] A negative slot clears all 40 slots of the bank. A slot from 0 to 39 clears one slot.
- [code] SSS2 stops category 3 and clears the second bank, which SHK2 (category 2) also uses. A sine shake from SHK2 on the same slot is therefore cleared too.
- [code] The command does not wait and makes no sound.

## Switch build

[code] The handler is T `0x8f400`. The slot defaults to 0. A slot above 39 returns without clearing. Otherwise the handler calls the stop helper T `0x63450` with category 3 (`mov w1,#3` at `0x8f458`) and returns 0.

[code] Category 3 maps to the second bank, the same bank as category 2 (table at T `0x235ed8`, entries 1 and 1). See SHS2 for the shared-bank detail.

### Mahoyo Switch

[code] The Mahoyo Switch build has no SSS2 dispatch.

## Steam build

[code] Stock WoH.exe has no SSS2 opcode. The nearest stock command is STQS (`0x272`), which sets a stop request on a slot. STQS takes one slot value and returns 0 without waiting (S `0x140103e60`). Steam keeps one shake state per slot, so the Switch two-bank behaviour does not carry over.

## Differences

[code] Switch clears the second bank of the slot. Steam's STQS clears the slot's single state.

## Unverified

[inferred] Whether a sine shake from SHK2 on the same slot stops with SSS2 has not been checked in game.
