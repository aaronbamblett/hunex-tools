# XSTP

XSTP starts the staff roll, the credits that run after the story. Knife reads it that way [knife]: it sets the story to play with auto and skip off, and runs the roll until the script calls XRSM. A script uses the pair to show the credits.

On Steam, XSTP is opcode `0x120`. Stock WoH.exe does implement it, but it starts an engine action and a task whose completion decides when the script continues. A Steam script that uses XSTP can stop if that action never completes, and the visible effect of that action is not established.

Source spelling: `_XSTP()`.

## Operands

None.

## Using it

Example: `_XSTP();` followed later by `_XRSM();` in the same script. The corpus uses one pair, in `scr0445`.

- On Switch, XSTP starts the roll and the dispatch returns [knife] (T `0x7c5b4–0x7c600`). XRSM ends the roll [knife]. Whether the statements in between wait for the roll is not established [inferred].
- On Steam, XSTP returns 1 and creates a task that waits for the engine action. The next statement runs only when that task completes [code] (S `0x1401097a0–0x140109852`, `0x140156ec0`).
- If the Steam action never completes, the script stays stopped [inferred]. Test the pair on both builds before relying on it.
- If an XSTP on Steam runs while the global action handle already exists, it returns 0 at once and starts nothing [code] (S `0x1401097b2`).
- Knife also stops the roll when the Switch F36 flag is 0 [knife].
- While the roll runs, knife keeps only the A and ZR inputs, and held ZR fast-forwards the roll at 32 times speed [knife].

## Switch build

[code] Operandless control action. T `0x77314` branches to `0x7c5b4`. If the active word at `[0x3515d8]` is nonzero, it calls `0x5db90`, clears that word, and sets the control word `0x9e5720` to zero through `0x40140`. It then writes **F036 = 1**, calls the action constructor `0x40550(1,1,0x24,0,0,0)`, and yields (`0x7c5b4–0x7c600`).

[knife] Knife makes the same call, with action kind 36 (`0x24`), for the staff roll. So the call above is the staff roll.

[code] The action constructor sets an action record under `0x9e5720`, with stride `0x134`, an active state, parameters and a callback table at `0x4638b8` (`0x40570–0x40618`). This is asynchronous engine work, not an unconditional stop of the VM or a music stop. No direct sound call appears in the dispatch block.

### Mahoyo Switch

[code] Witch on the Holy Night reaches its XSTP handler through the compare at W `0x58094`. On a match it continues at W `0x580a0`, which calls routines `0x3e6f0`, `0x20c40` and `0x21030`. The action it starts has not been identified [inferred].

## Steam build

[code] Opcode `0x120` (H recipe `_XSTP`), handler S `0x1401097a0`. If the global handle at `0x1405aaf30` already exists, the handler returns 0. Otherwise it requests engine action `0x5a40` through `0x14006f960`, creates a task at VM `+0x24e8` with vtable `0x140284130`, and returns 1 (S `0x1401097b2–0x140109852`).

[code] The task update at S `0x140156ec0` polls the engine action through `0x1400e42d0` while task `+0x10` is zero. Result 0 advances to completion and calls `0x1400e4520`. Result 2 returns 1, and other initial results return -1 (S `0x140156ed8–0x140156f24`). A cancellation field at task `+0xc` also ends the update (S `0x140156eca`, `0x140156f25`). Completion therefore depends on the engine action's status, not on a duration operand.

[data] Mahoyo uses `0x120` three times in 250 raw files. Example: `raw/d_8.chs@0x217e4`, after presentation commands.

## Differences

[code] Switch sets F036 and constructs its action. Steam uses the global handle and action `0x5a40`, plus a task. The Steam handler does not assign the VM's F036 (S `0x1401097a0–0x140109852`; T `0x7c5e8`).

[inferred] A task whose engine action never reaches completion can hold the script. This dependency is not visible in a generic description of XSTP as a stop and resume.

## Usage

[data] 2 lexical occurrences in the corpus, neither early (`dump/scr0445.txt:1`). The call is statement 2346 (one-based), `_XSTP();`, after `_ATSV();` and before `_WTTM(16,1);`. The paired `_XRSM();` is statement 2435.

## Unverified

[inferred] Switch's action kind 36 and Steam's action `0x5a40` are different identities, so the Steam completion test and the visible effect of the roll are not established.

[knife] gives the Witch on the Holy Night XSTP handler at W `0x5ed94`. The dispatch in that build reaches the handler at W `0x580a0`, and the two addresses are not reconciled.
