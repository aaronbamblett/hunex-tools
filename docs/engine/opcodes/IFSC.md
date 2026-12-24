# IFSC

IFSC tests whether the game was started from the gallery. On Switch it carries on when the test passes and otherwise jumps to its label [knife]. It shows nothing and plays no sound. The corpus has two uses, one of them in the gallery's archive scene.

On Steam the statement has the stock opcode `0x130`. The Steam test is a different check: it jumps unless the engine's state field that F024 writes equals 1 [code].

Source spelling: `_IFSC(,LV00000)`.

## Operands

| Position | Meaning | Values |
|---|---|---|
| 0 | Unused. The corpus leaves it empty. | Not read on either build [code]. |
| 1 | Label. The jump target when the test fails. | A symbolic label, for example `LV00000`. |

## Using it

Example: `_IFSC(,LV00000);` continues when the test passes and jumps to `LV00000` when it fails.

- On Switch the statement continues when the engine byte at `0xA1B208` is nonzero, and jumps to the label when it is zero [code] (T `0x76ce8–0x76cf0`, `0x48b70–0x48b78`).
- On Steam the jump is taken unless the field that F024 writes is 1 [code] (S `0x140109a00–0x140109a28`). A script that sets F024 to 1 on Switch needs that same value on Steam for the branch to agree.
- The test reads engine state. It is not a timed wait, and the statement draws and plays no audio [code].

## Switch build

[code] `empty,label` calls the getter at T `0x48b70`, which returns the byte at `0xA1B208`. A nonzero result exits to `0x76730`, the unknown-command path, so the statement is skipped and the following one runs. Zero copies the label and jumps to it (`0x76cf0`, `0x7c304`).

[code] The byte is set to 1 by the native menu dispatch at T `0x49c34–0x49c94`. It is cleared by the native title and load paths (T `0x49e34–0x49e4c`, `0x4a2a4–0x4a2b4`, `0x4a300–0x4a310`, and the clearing helper at `0x48b60`). So the byte is not a constant platform check.

### Mahoyo Switch

[code] Witch on the Holy Night dispatches IFSC at W `0x57fe8`, which calls the routine at W `0x58d4c`. In that build the getter at W `0x294e0` always returns 0 [code] (W `0x294e0–0x294e4`). [inferred] A zero result takes the label path, so the statement always jumps there.

## Steam build

[code] The hunex-chs recipe pushes 1, calls opcode `0x130`, compares for equality, and jumps when the result is false (`src/recipes_data.rs`, `src/compile.rs`). The handler at S `0x140109a00` pushes the engine state field at `[VM+0x2508]+0xc`. Native code updates that field from F024 (S `0x14007c015–0x14007c01f`). The branch is therefore taken when the field is not 1.

[data] Mahoyo uses `0x130` six times in 250 raw files. Example: `raw/c_5.chs@0x404`, preceded by a push of 1.

## Differences

[code] Switch tests a byte for zero or nonzero. Steam compares a 32-bit field with exactly 1. The two can disagree on a value such as 2 (T `0x76cec`; `src/compile.rs`).

[knife] reads the Switch test as continuing only when the game was started from the gallery. That matches the byte's name in the gallery-entry writers, but the byte's meaning is not checked against the gallery itself.

## Usage

[data] 2 lexical occurrences in the Tsukihime script corpus, neither early. Example: `dump/scr0192.txt:1`, statement 10, `_IFSC(,LV00000);`, after RDAS and before the F053 update. The other is in the archive scene, `dump/scr0528.txt`, ahead of its G008 dispatch.

## Unverified

[inferred] The Switch byte's full lifecycle is not confirmed, and the Steam test does not track it. Branch results can differ when the two predicates disagree. This is not player-visible in the corpus.

