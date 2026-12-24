# ZD

ZD is a message marker that shows no dialogue. It does not wait for a click and plays no voice. It records the same read and skip history as ZM, the message display command, but it has no display of its own.

The Steam build has no stock ZD opcode, and the compiler has no ZD recipe. A script that uses ZD must have the statement removed or rewritten before it compiles for Steam. Renaming it to ZM is wrong: ZM emits the message opcode `0x140`, which can wait for input.

Source spelling: `_ZD1b395($007927)`.

## Operands

| Position | Meaning | Values |
|---|---|---|
| 0 | Suffix: a history group and a sequence, read from the command name. Three hex digits for the group, two for the sequence. | Five hex digits, for example `1b395` gives group `0x1b3` and sequence `0x95`. |
| 1 | Text ID: a decimal token that names the text. | Not the suffix. Suffix decoding reads only the command name. |

## Using it

Example: `_ZD1b395($007927);` records history for the text `$007927` without showing it.

- No dialogue and no click wait on Switch [code] (T `0x7849c–0x784ac`; the D branch continues at `0x76730`).
- The shared bookkeeping still runs on Switch, so ZD is not a completely effect-free dummy [code] (T `0x77c10–0x77cf0`).
- Steam has no ZD recipe [code] (`src/source.rs`, `src/recipes_data.rs`). A script must drop or rewrite it, not rename it.

## Switch build

[code] `ZD` with five hex digits and a text argument takes part in the same three-digit group and two-digit sequence bookkeeping as ZM. It writes the current and remembered suffix fields and checks read and skip state (T `0x77c10–0x77cb0`, `0x77ccc–0x77cf0`).

[code] It does not display dialogue or add a click wait. After the shared bookkeeping, T `0x7849c–0x784ac` sends Y to its label path and M to `0x7c380`. D continues at `0x76730`. The D branch calls no message routine and no direct voice starter.

The Mahoyo Switch dispatch for ZD has not been checked on this page.

## Steam build

[code] The compiler canonicalizes ZM, ZZ and ZY only. ZD is not a compiler family and has no message recipe (`src/source.rs`). Renaming it to ZM would emit message opcode `0x140`, whose handler can install a yielding native task at S `0x14010af59–0x14010af6a`.

[data] Mahoyo's 250 raw Steam dumps contain message opcode `0x140` 23,139 times but no ZD-specific encoding, because bytecode does not keep source family suffixes. Those calls cannot be counted as ZD markers (`raw/1_0.chs@0x760` is an ordinary message).

## Differences

[code] A rename would add a dialogue or input wait that Switch does not have. Dropping the statement avoids the wait, but it also drops the suffix history written at T `0x77c98–0x77cb0`. That history feeds Switch's read and skip compare and its save block.

[inferred] Neighbouring ZD and ZM statements with equal text are not proof that ZD is a duplicate display. Different suffixes and shared read and skip state can still matter (T `0x77c98`; `dump/scr0119.txt:1`).

## Usage

[data] 18 lexical occurrences in the Tsukihime script corpus, of which 14 are early (`dump/scr*.txt:1`). Example: `dump/scr0082.txt:1`, statement 3617, `_ZD1b395($007927);`, after dummy statements and before the real F823 and C resets and the following ZM. The suffix group is 0x1b3 and the sequence 0x95; the text token is decimal 7,927.

## Unverified

[inferred] The Steam statement that would replace a dropped ZD, and whether it keeps the read history, is not identified.
