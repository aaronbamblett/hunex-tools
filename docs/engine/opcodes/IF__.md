# IF__

IF__ compares a script variable with a value, and jumps to a label when the comparison is false. It shows nothing and plays no sound. Scripts use it to branch on flag values.

The Steam build has stock opcodes for the same test (flag read `0xEA`, comparison `0x30` to `0x35`, conditional jump `0x19`), so no patched executable is needed. The Steam values are 32-bit, and the Switch values are 16-bit; see Differences.

Source spelling: `_IF__(F026,ne,0,LV00000)`.

## Operands

| Position | Meaning | Values |
|---|---|---|
| 0 | Left side: a variable (`F`, `G`, or the underscore compatibility names). | For example `F026`. |
| 1 | Comparison. | `eq`, `ne`, `gt`, `ge`, `lt` or `le`. The corpus uses all six. Knife also reads `an` (left AND right is nonzero) [knife]; no corpus statement uses it. |
| 2 | Right side: a literal or a variable. | For example `0`. |
| 3 | Label. | A symbolic label, for example `LV00000`. The jump is taken when the comparison is false. |

## Using it

Example: `_IF__(F026,ne,0,LV00000);` jumps to `LV00000` when `F026` is zero, because `ne 0` is false then. It continues when `F026` is nonzero.

- The jump is taken on false, not on true [code] (T `0x77ad4`, `0x7bfe8–0x7c310`).
- Equality compares the low 16 bits on Switch. Ordered comparisons sign-extend 16 bits [code] (T `0x7bf44–0x7bfd0`).
- On Steam the values are 32-bit [code] (S `0x14007dc00`).
- A nonzero engine word at `[0x351a28]` suppresses the command on Switch [code] (T `0x77ad4–0x77ae0`).

## Switch build

[code] `left,comparison,right,label` is a jump on false for the textual `eq`, `ne`, `gt`, `ge`, `lt` and `le` comparisons. Dispatch is at T `0x77ad4`, left-side resolution at `0x77b4c–0x79bd8`, right-side resolution at `0x7ba18–0x7ba70`, and the textual comparisons at `0x7bf18–0x7bfd4`. A true result continues at `0x76730`. A false result parses operand 3 and resolves the label through `0x7bfe8–0x7c310`.

[code] Equality compares the low 16 bits. Ordered comparisons sign-extend 16 bits (`0x7bf44–0x7bfd0`).

[code] F, G and underscore compatibility reads are recognized on this path. C is not handled as the relative destination bank here (T `0x77b58–0x77b80`, `0x7ba28–0x7ba70`). The statement reads flags and writes the script continuation. It does not draw or start audio.

[code] The shared continuation path resumes dispatch at once. The interpreter's 1,000-statement budget yields at T `0x76738–0x7673c`. IF__ has no condition-polling wait of its own. Numeric comparison selectors use a separate path (`0x7be20–0x7bec4`), and the textual rules do not carry over to it.

### Mahoyo Switch

[code] Witch on the Holy Night matches IF__ at W `0x57ff8`. A match continues at W `0x58000`, and any other name goes to the unknown-command path at W `0x57508`. The rest of its handler is not checked on this page.

## Steam build

[code] The compiler emits a flag read `0xEA`, the right-hand value, the comparison `0x30` to `0x35`, the target, and then `0x19` with an immediate of 0 (the H compiler; H recipe `_IF__`). The conditional jump at S `0x14007cb00–0x14007cb5a` takes the target and the predicate. An immediate of 0 selects a predicate of zero. The jump changes the VM instruction pointer at `+0x38` and returns 0, with no wait, draw or audio (S `0x14007cb54`).

[code] Steam values are 32-bit. F, G and `_D` addressing follow the layout in the WKST page (see WKST).

[data] Mahoyo has 150 flag reads and 1,071 conditional jumps in 250 raw scripts. These include entry dispatch and other predicates, so they are not 1,071 IF__ statements. Example: `raw/1_0.chs@0x7c08–0x7c20` reads F024, compares it with 1 and jumps on false before the return macro.

## Differences

[code] Switch compares 16-bit values and Steam compares 32-bit values. The two can diverge after overflow or a negative assignment (T `0x7bf44–0x7bfd0`).

[knife] compares full values with no 16-bit wrap. The Switch code compares the low 16 bits for `eq` (`uxth`) and sign-extends them for ordered comparisons (`sxth`) (T `0x7bf48–0x7bf4c`, `0x7bfc8–0x7bfcc`), so the Switch reading above stands.

[inferred] Branch parity also depends on how the flag's owner restores it and on the execution mode. No IF__ handler waits by itself, but a wrong branch can reach a different later wait (`0x77ad4`; S `0x14007cb54`).

## Usage

[data] 1,194 lexical occurrences in the corpus, of which 147 are early in the script (`dump/scr*.txt:1`). All use four operands. The comparison counts are eq 645, ne 521, ge 22, lt 4, gt 1 and le 1. Example: `dump/scr0001.txt:1`, statement 17, `_IF__(F026,ne,0,LV00000);`, after RDAS and before the scene reset. This is a false jump when F026 is zero.

[data] The right-hand values are 552 distinct values in the range 0 to 2007, none above 32767. The left-hand side uses 31 distinct flags. The 544 uses on `G008` hold a scene selector in the range 0 to 8017. Every other flag holds a small state value.

## Unverified

[inferred] No corpus flag is known to hold a value from 32768 to 65535, so every corpus comparison gives the same answer on both builds. This is a static reading, not a runtime check.

[inferred] Signed boundary values on ordered comparisons, and the effect of native mode suppression, have not been checked on either build.
