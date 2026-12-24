# IFLA

IFLA jumps to a label when the game is not running in a given language. Scripts use it to skip a line or a picture that belongs to one language only. Stock WoH.exe has an opcode that supplies the current language (`0x12f`), so a script that uses it needs no patched executable.

Source spelling: `_IFLA(0,OTHER,LV00000);`.

## Operands

| Position | Meaning | Unit or values | Default |
|---|---|---|---|
| 0 | Language | 0 Japanese, 1 English, 2 Simplified Chinese, 3 Traditional Chinese on Steam [code]. 0 is Japanese on Switch too [knife]. | none |
| 1 | Label the Switch build jumps to when the current language is a different one | a label name | none |
| 2 | Label the Steam build jumps to in the same case | a label name | none |

## Using it

Example: `_IFLA(0,OTHER,LV00000);` carries on with the next statement when the language is number 0. For any other language it jumps to `OTHER` on Switch and to `LV00000` on Steam [code].

- [code] The test is "jump when different", not "jump when equal".
- [data] The `hunex-chs` compiler has a recipe for this one call only (`0`, `OTHER`, `LV00000`). Other operands have no recipe.

## Switch build

[code] The Mahoyo Switch build dispatches IFLA at W `0x559e0`, with a second site at W `0x57850`. It parses operand 0 (W `0x36260`), gets the current language number (W `0xffb0`), and compares the two (W `0x559fc`). When they are equal the statement does nothing. When they differ it reads the label in operand 1 and jumps. [knife] knife implements the same rule.

[data] Tsukihime's Switch build dispatches the code, but no Tsukihime script uses it.

## Steam build

[code] The compiler emits 0, opcode `0x12f`, an equality test, the label in operand 2, and a conditional jump that is taken when the test fails. The test runs when the script does, not when it is compiled.

[code] The handler for opcode `0x12f` is S `0x1401099d0`. It takes nothing from the stack, pushes one engine value (S `0x1402df5b8`) and returns 0, so the script can compare the value and branch. That value is the current language number.

## Differences

[code] On Switch the command does the comparison and the jump, to operand 1. On Steam the opcode only supplies the number, the script compares and jumps with ordinary opcodes, and the target is operand 2.

## Usage

[data] 1 call in the Mahoyo corpus, `_IFLA(0,OTHER,LV00000);`.

## Unverified

[inferred] Whether the Switch build numbers English and Chinese the same way as Steam.
