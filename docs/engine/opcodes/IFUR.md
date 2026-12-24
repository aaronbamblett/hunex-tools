# IFUR

IFUR jumps to its label when every ending in the Q&A ending list (completion indices 533 to 556) is complete. Otherwise it carries on. It shows nothing and plays no sound. Only one corpus scene uses it, the bonus classroom scene that opens with a check on the completed endings.

Stock WoH.exe has no IFUR opcode, and the hunex-chs compiler has no IFUR recipe. A Steam script cannot use IFUR without a patched executable or a rewrite into flag tests.

Source spelling: `_IFUR(1,COMP_CHECK_OK,LV00000)`.

## Operands

| Position | Meaning | Values |
|---|---|---|
| 0 | Unused. The corpus writes `1`. | Not read [code]. |
| 1 | Label: the jump target when every ending from 533 to 556 is complete. | A symbolic label, for example `COMP_CHECK_OK`. |
| 2 | Unused. | Not used on either build [code]. |

## Using it

Example: `_IFUR(1,COMP_CHECK_OK,LV00000);` jumps to `COMP_CHECK_OK` when endings 533 to 556 are all complete, and otherwise carries on to the next statement. The third operand is not used.

- The jump is taken only when all 24 indices are complete. Index 557 is not part of the test [code] (T `0x78d58–0x78d70`, `0x8fbb0–0x8fbe0`).
- IFUR does not wait and does not write a flag. It only chooses the continuation [code].

## Switch build

[code] Dispatch at T `0x78d58` parses operand 0 and discards its value. It calls the completion helper `0x8fbb0` with selector 1 unconditionally. Selector 1 tests the persistent completion bits: bits 5 to 15 of the word at `+0x29a` (mask `0xffe0`) and bits 0 to 12 of the word at `+0x29c` (mask `0x1fff`) (`0x8fbb8–0x8fbe0`). Those bits cover indices 533 to 556, and 557 is outside them.

[code] A zero return means every bit is set. The statement then jumps through the second operand. A nonzero return means something is missing, and the statement carries on (`0x7ad84`, `0x7bff0`, `0x7c304`). The third operand is not used as a false branch on this path.

[code] The bits are produced by the completion writers on the RTST and RDED path. The statement itself does not poll, draw or play audio.

## Steam build

[code] H's command table has no IFUR recipe, so Steam has no compiled form. Flag expressions and the conditional jump at S `0x14007cb00` are the only primitives a rewrite could use. The completion indices belong to the Switch engine, not to a generic recipe.

## Differences

[code] The completion bits live in the Switch's persistent state. They are a separate store from the Switch suffix read bytes (`0x3513c0`, read at T `0x77cd4`) and from Steam's per-script read bitmaps (tested at S `0x1400e7f27`).

[inferred] A save made by a build that does not write these completion bits cannot reconstruct the earlier completions from this test alone.

## Usage

[data] 1 lexical occurrence in the Tsukihime script corpus, `dump/scr0519.txt:1`, statement 5, `_IFUR(1,COMP_CHECK_OK,LV00000);`, after PGST and before RTM_. An incomplete list falls through to that return, and a complete one reaches the continuation.

[data] Scene 519 is the bonus classroom, scene 1024 in the scene map. The Ending List's bonus entry jumps to scene 1024 at `LBL_COMPOK`, so it skips this gate. Only `GOTO_QA_25` in `dump/scr0529.txt` uses a plain `_JUMP(1024)` that passes through it.

[knife] reads the same test in Witch on the Holy Night as well, as jumping when every ending in 533 to 556 is complete. A search of the Mahoyo Switch dispatch code at W `0x57000–0x5a000` finds no IFUR compare constant [code], and that build has no IFUR statements in the corpus [data]. The two readings conflict, and the search covers only that range. Either way no corpus result changes.

## Unverified

[inferred] Clearing one required bit has not been tested on the Switch build. Which player path, if any, reaches the plain `_JUMP(1024)` in `dump/scr0529.txt` is not known.
