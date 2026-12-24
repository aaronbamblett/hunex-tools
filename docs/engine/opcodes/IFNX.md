# IFNX

IFNX does nothing on Switch. It looks like a conditional branch, but the Switch engine has no handler for it, so the statement is skipped and the script carries on. It shows nothing and plays no sound.

On Steam, IFNX is not a no-op. The Steam compiler lowers it the same way as IFP4, and the lowering pushes zero, so the compiled jump is always taken. Scripts should not use IFNX for the Steam build. Remove it, or write the Switch result directly.

Source spelling: `_IFNX(,LV00300)`, with the first operand empty.

## Operands

Two operands in the corpus: an empty first operand and a symbolic label. Switch does not read either of them.

## Using it

Example: `_IFNX(,LV00300);` is skipped on Switch and runs its jump on Steam.

- On Switch the statement is skipped and the next statement runs. Operands are not read, the label is not resolved, and no flag changes [code] (T `0x76730`).
- On Steam the statement jumps to its label every time [code] (H recipe for the empty-first-field form; the H compiler; S `0x140109a30`).
- Do not use IFNX to choose between two blocks. On Switch the statement after IFNX always runs.

## Switch build

[code] IFNX is an undispatched no-op. [knife] also treats it as a no-op, so the statement after it runs. The Switch dispatch tree has no IFNX match, so execution takes the unknown-command path at T `0x76730`. That path increments the statement counter and continues. It does not read operands, resolve the label, change flag state, draw, play or install a wait (Switch dispatch inventory; first-letter table at T `0x2355d0`). The interpreter's 1,000-statement budget can still yield (T `0x76738`).

### Mahoyo Switch

[inferred] The Mahoyo Switch build is expected to skip IFNX too, since it has no dispatch entry for it [data]. The dispatch has not been traced on this page.

## Steam build

[code] The compiler has an empty-first-field, label recipe that pushes 1, calls `0x131`, compares for equality, and jumps on false (H recipe for the empty-first-field form; the H compiler). S `0x140109a30` pushes zero, so this lowering always jumps. The handler returns at once, with no display, audio or wait (S `0x140109a30–0x140109a4f`, conditional jump `0x14007cb00`).

[data] Mahoyo's original 250 CHS files contain 39 calls to `0x131`, which IFP4 shares. Example: `raw/1_1.chs@0x401c`. Bytecode alone does not recover the source spelling. The Switch inventory also finds IFNX undispatched in the Mahoyo scripts (Switch dispatch inventory).

## Differences

[code] On Switch the statement is skipped. On Steam the compiled jump is taken. Passing the statement through to the Steam compiler therefore changes which statement runs next (T `0x76730`; H recipe for the empty-first-field form; S `0x140109a30`).

[inferred] The statement also uses part of the interpreter's statement budget (T `0x76738`). Removing it from a script may change scheduler timing, which has not been measured.

## Usage

[data] 233 lexical occurrences in the corpus, of which 11 are early in the script (`dump/scr*.txt:1`). Example: `dump/scr0008.txt:1`, statement 524, `_IFNX(,LV00300);`, after a ZY label and before an alternate STCH presentation block. The apparent platform branch does nothing on Switch.

## Unverified

[inferred] The Switch and Steam outcomes at the corpus boundary have not been compared on screen.
