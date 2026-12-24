# SELD

`_SELD` shows the choice rows that `_SELR` registered, waits for the player to pick one, and stores the picked row's authored value in the destination. The script then branches on that value with `_GOTS`. A second, optional operand gives a choice id, which Switch uses to record history. The stock Steam opcode is `0x161`. Its recipe takes only an empty second operand, so the choice-id form must be rewritten before it compiles for Steam.

Source spelling: `_SELD(_D000,1)`.

## Operands

| Position | Meaning | Allowed values and default |
|---|---|---|
| 0 | Result destination | A variable. Steam's recipe accepts `_D000` only. [code] |
| 1 | Choice id | Optional. Switch sets history and seen state from it. Steam's stock recipe accepts it empty only. [code] |

## Using it

- [code] `_GOTS` branches on the authored value of the picked row, not on its displayed position (Switch T `0x81ab0`; Steam S `0x140155ae8`).
- [code] `_SELD` waits for the choice to be confirmed. Nothing after it runs until then.
- [code] On Steam, the choice rows are shown by the ordinary choice task, which has no memory of rows the player has already seen.
- [knife] On Tsukihime Switch, the options appear as lines under the page.
- [data] 170 uses in the corpus, 22 of them early. Example: `dump/scr0004.txt:1`, statement 2645, `_SELD(_D000,1);`. It follows three `_SELR` rows and precedes `_GOTS`.

## Switch build

T addresses are offsets in the Switch module `main.bin`.

[code] Starts choice mode 1 at T `0x7caa4`, using the rows that `_SELR` registered. Operand 0 is the result destination, and operand 1 is the optional choice id. The id is stored in a shared halfword (`0x7ce5c` to `0x7ce6c`). The history handler at `0x8ff30` reads three integers per id from the table at `0x23df18`, and sets history bits for the id. Choice id 1 maps to history 605, 606 and 607.

[code] On entry, the handler reads the seen byte for the choice id (`0x7ce84` to `0x7ce98`) and passes its nonzero state to `0x3c440(1, seen)`. The speed selector `0x3c460` consumes it. Choice processing waits for confirmation. The handler at `0x81ab0` stores the selected authored value, not the row position, in the destination variable. Confirmation ORs `1 << option_value` into the seen byte for the choice id (`0x81ae4` to `0x81b10`).

[code] Choice text construction calls `0x3c460(1)` at T `0x826e8`. That selects the configuration halfword at `+0x10` when the mode word is 1, and `+0xe` otherwise (T `0x3c460`). The seen byte therefore selects only the text speed of choice option text. [inferred] This is the only effect of the seen byte on screen.

[code] No drawing code reads the seen array, so rows are drawn the same way at every visit.

[code] The skip and read check tests other banks (`0x3513c0`) and never reads the seen array. [inferred] Switch does not skip through seen choices.

[data] The history bits feed a 277-entry Switch list screen only (T `0x10920`, table `0x345ff8`). 84 of its 277 entries gate on those bits, and 77 of them use bits from the 82 ids that scripts pass to `_SELD`. No script reads those bits.

## Steam build

S addresses are virtual addresses in the stock Steam `WoH.exe`.

[code] Opcode `0x161`, handler at S `0x140049c20`. It pops its stack values and constructs a choice task, with chosen index -1. The hunex-chs recipe accepts destination `_D000` and an empty second operand.

[code] Completion at S `0x140155ae8` resolves the chosen row to its authored value and writes the destination. The popped values are stored on the task at `+0x70`, `+0x74`, `+0x78` and `+0x7c`. Completion reads `+0x70` and `+0x74` as destination bank and index. For bank 2, the index is taken as an offset from 600. The task is attached to `VM+0x24e8`, and the handler returns 1, so execution waits on the task.

[code] The handler stores no choice id and no seen state. Completion writes only the chosen value. The choice UI has no seen state to consult. [inferred] Steam has no seen-choice memory.

[data] Mahoyo has 100 `0x161` calls. `raw/test_script.chs@0x2118` follows the row registration and pushes the same four constants. The corpus has 423 choice rows in total (`raw/test_script.chs`, SELR).

## Differences

[code] Switch records history and seen state for each choice id. Steam records neither. Steam's choice completion writes only the authored value.

[inferred] Because the seen byte affects only the text speed of choice text on Switch, the difference is in how already-read choice text is typed, not in which rows appear.

## Unverified

- [inferred] The Switch choice-id history marks and their effect on the 277-entry list screen have not been compared with a Switch build run in an emulator.
- [inferred] Native consumers of the reserved history slots, and save, load and restart, have not been checked against Steam.
- [inferred] The Steam task setup (the chosen index of -1 and the stack order of the four popped values) was read in part only.
