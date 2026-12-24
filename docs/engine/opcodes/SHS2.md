# SHS2

SHS2 stops the sine shake started by SHK2 (category 2) on one slot, or on every slot when the slot is negative. It takes effect at once, with no fade and no wait. Scripts use `_SHS2(-1)` to end a sine shake on every slot.

Source spelling: `_SHS2(-1)`.

The Tsukihime Switch build uses this command. [code] Stock WoH.exe has no SHS2 opcode.

## Operands

| Position | Meaning | Unit or values | Default |
|---|---|---|---|
| 0 | Slot | 0 to 39; negative clears all 40 slots; above 39 does nothing | 0 |

## Using it

Example: `_SHS2(-1);` stops every slot's sine shake in the second bank.

Traps:

- [code] A negative slot clears all 40 slots of the bank. A slot from 0 to 39 clears one slot.
- [code] SHS2 stops category 2 and, because categories 2 and 3 share the second bank, it also clears any category-3 shake (SSW2) on the same slot. SSS2 clears the same bank.
- [code] The command does not wait and makes no sound.

## Switch build

[code] The handler is T `0x8f120`. The slot defaults to 0. A slot above 39 returns without clearing. Otherwise the handler calls the stop helper T `0x63450` with category 2 (`mov w1,#2` at `0x8f178`) and returns 0.

[code] The stop helper selects the bank by category through the table at T `0x235ed8`. Categories 2 and 3 both map to entry 1, the second bank (the table holds 0, 1, 1). The helper does not check which category wrote the record, so a category-2 stop clears a category-3 shake on the same slot.

### Mahoyo Switch

[code] The Mahoyo Switch build has no SHS2 dispatch.

## Steam build

[code] Stock WoH.exe has no SHS2 opcode. The nearest stock command is STQS (`0x272`), which sets a stop request on a slot. STQS takes one slot value and returns 0 without waiting (S `0x140103e60`). Steam keeps one shake state per slot, so the Switch two-bank behaviour does not carry over.

## Differences

[code] Switch clears the second bank of the slot. Steam's STQS clears the slot's single state. Switch's slot range is 0 to 39.

## Unverified

[inferred] Whether a category-3 shake on the same slot stops with SHS2 has not been checked in game.
