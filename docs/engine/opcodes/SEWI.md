# SEWI

SEWI opens the chapter picker (called WIK in the engine): 14 figures on a black screen, with the one under the pointer in colour. The player's pick is stored as a number from 0 to 13 in a variable, and the script waits until the player picks.

Source spelling: `_SEWI(_D000,);`.

## Operand

One variable reference. The picked figure's number, from 0 to 13, is stored in this variable. The corpus uses `_D000` in both calls. [data]

## Using it

Example: `_SEWI(_D000,);` opens the picker and stores the chosen figure in `_D000`. Later statements read `_D000` to branch on the chapter.

Traps:

- [knife] The script waits for the player to choose. Nothing after SEWI runs until then.
- [knife] The picker has 14 figures, so values 0 to 13 are the only results.

## Switch build

[code] The Mahoyo Switch build dispatches SEWI at W `0x5b314` (`b.eq` to `0x5f2c8`) and calls the helper at W `0x6eac0`. That helper stores 6 in the choice-mode word, which selects the WIK picker. The rest of the picker is not covered by this page.

[knife] Knife implements this as the WIK picker: a choice with 14 figures (values 0 to 13) drawn over black. The choice waits for the player, like every other choice.

[data] Tsukihime's Switch build has no dispatch for the code and no uses.

## Steam build

[code] Opcode `0x164` (recipe `_SEWI:0`, two operands, call 356). The recipe pushes four literal words, 0, 2, 0 and 2, and the handler is at S `0x14004a0e0`.

[code] The handler pops four values. It then sets fields in the engine's choice state (a flag and a count of 1, among others), creates a 0x178-byte task object, and stores it in the script's wait slot when that slot is free. It returns 1, so the script waits.

## Differences

[inferred] Both builds take one variable reference and wait for a pick. The Steam picker's figures and its result range are not yet confirmed to match the Switch picker's 0 to 13.

## Usage

[data] 2 calls in the Mahoyo corpus, both with `_D000` as the variable. These are static counts, not execution counts.

## Unverified

[inferred] What each of the four values the Steam handler pops means, which of them the picked figure is written to, and the layout the Steam picker draws.
