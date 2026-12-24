# XRSM

XRSM ends the staff roll that XSTP started. Knife reads it as ending the roll on the next frame and clearing the story's F36 flag [knife].

On Steam, XRSM is opcode `0x121`. It releases the engine action that XSTP created. It does not wait, draw or play sound.

Source spelling: `_XRSM()`.

## Operands

None.

## Using it

Example: `_XRSM();` after `_IF__(G70,eq,0,LV00400);`, paired with the earlier `_XSTP();` in the same script. The corpus uses one pair, in `scr0445`.

- On Switch, XRSM marks the roll's action record as finished. The record is the one XSTP set up [code] (T `0x40980–0x40998`).
- On Steam, XRSM releases the global action handle that XSTP created, and clears it [code] (S `0x140109860`, `0x14006fd60`).
- Calling XRSM with no staff roll running does nothing on Steam, because the handle is null [code] (S `0x140109864–0x14010988d`).

## Switch build

[code] Operandless control action at T `0x77a70`. It calls `0x40980(1,1)` and continues at `0x76730`. The helper writes 1 to the `+0x2c` field of action record `0x9e5720 + 0x134 × 1` and returns zero (`0x40980–0x40998`). It signals the action that XSTP started. It does not clear F036, draw, play or yield in this dispatch block.

### Mahoyo Switch

[code] Witch on the Holy Night reaches its XRSM handler through the compare at W `0x57d80`. On a match it calls `0x21400` with arguments 1 and 1 at W `0x587d4–0x587dc`.

## Steam build

[code] Opcode `0x121` (H recipe `_XRSM`), handler S `0x140109860`. If the global handle at `0x1405aaf30` is nonnull, it calls `0x14006fd60(engine, handle)` and clears that global. If the handle is null, it does nothing. It returns 0 with no VM wait, task creation or direct sound operation (S `0x140109864–0x14010988d`).

[data] Mahoyo uses `0x121` three times in 250 raw files. Example: `raw/d_8.chs@0x238f4`, after an explicit WTTM call. XSTP creates the matching global handle at S `0x1401097ea`.

## Differences

[code] The Switch block continues without waiting. The Steam handler also returns 0, but it clears the stored handle straight after the engine call. Neither block shows the whole visible or input restoration, which happens elsewhere.

[inferred] Native handle ownership, cancellation, repeat calls and save or load during the roll can change the result, even when the script pair compiles (`0x1405aaf30`; Switch action record `0x9e5880`).

## Usage

[data] 2 lexical occurrences in the corpus, neither early (`dump/scr0445.txt:1`). The call is statement 2435 (one-based), `_XRSM();`, after `_IF__(G70,eq,0,LV00400)` and before `_WTTM(100,1);`. The paired `_XSTP();` is statement 2346.

## Unverified

[knife] reads XRSM as clearing F036 and ending the roll mode. The helper at T `0x40980` writes only the `+0x2c` field of the action record, so whether F036 is cleared is not established.
