# SQS2

SQS2 stops the random shake started by SQK2 (category 1). With a slot number it stops that slot; with a negative slot it stops every slot. It takes effect at once, with no fade and no wait. Scripts use `_SQS2(-1)` to end a broadcast shake.

Source spelling: `_SQS2(-1)`.

The Tsukihime Switch build uses this command. [code] Stock WoH.exe has no SQS2 opcode.

## Operands

| Position | Meaning | Unit or values | Default |
|---|---|---|---|
| 0 | Slot | 0 to 39; negative clears all 40 slots; above 39 does nothing | 0 |

## Using it

Example: `_SQS2(-1);` stops category 1 on every slot. `_SQS2(5);` stops it on slot 5 only.

Traps:

- [code] A negative slot clears all 40 slots of the bank. A slot from 0 to 39 clears one slot.
- [code] The stop clears the first bank only. The second bank, used by SHK2 and SSW2, is left alone.
- [code] The command does not wait and makes no sound.

## Switch build

[code] Dispatch compares at T `0x791e0` and calls the handler T `0x8ed10` from `0x79514`. The slot defaults to 0 (`0x8ed54` to `0x8ed5c`). A slot above 39 returns without clearing (`0x8ed64`). Otherwise the handler calls the stop helper T `0x63450` with category 1 (`mov w1,#1` at `0x8ed68`) and returns 0.

[code] The stop helper clears the bank of that category. For a negative slot it clears 40 slots; for a slot from 0 to 39 it clears one. Category 1 uses bank 0, the first bank (table at T `0x235ed8`, entry 0).

### Mahoyo Switch

[code] The Mahoyo Switch build has no SQS2 dispatch.

## Steam build

[code] Stock WoH.exe has no SQS2 opcode. The nearest stock command is STQS (`0x272`), which sets a stop request. STQS takes one slot value and returns 0 without waiting (S `0x140103e60`). A slot from 0 to 63 is accepted, and a negative slot runs the same stop over the list of records it finds. Steam keeps one shake state per slot, so the stop reaches the slot's single state rather than a category bank.

## Differences

[code] Switch clears a bank in the slot; Steam's STQS sets one stop request for the slot's single state. Switch's slot range is 0 to 39 and the stock opcode accepts 0 to 63.

## Unverified

[inferred] Whether the Steam STQS negative path stops every slot the Switch command would stop has not been compared in game.
