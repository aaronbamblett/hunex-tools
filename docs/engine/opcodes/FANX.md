# FANX

A compatibility spelling that does nothing on either build. It reads no operands, changes no state, installs no wait and makes no sound or picture change. Its name suggests a fade, but it is not one. Stock Steam opcode `0x201` is the no-op handler.

Source spelling: `_FANX(1,0,0)`.

## Operands

Operands are not read on either build. The Steam compiler accepts two literal shapes only: three values `(1,0,0)` and four values `(1,0,0,0)`. [code]

## Using it

- Do not use it for a transition. Both builds do no transition work. [inferred]
- It installs no wait on either build, so the next statement runs at once. [code]
- Any other shape is rejected by the Steam compiler, because only the two literal shapes are accepted. [code]
- The corpus uses this command 2,741 times, 229 of them in scr0001 to scr0123. Of these, 2,723 have three values and 18 have four. [data]
- Example: `_FANX(1,0,0);` (scene 1, statement 212), between `_STCP` and `_STMA`. [data]
- The image look-ahead still reads the statement, but only to preload images. [knife] It changes no screen or state. [knife]
- Mahoyo's scripts use the matching Steam opcode 154 times. [data]

## Switch build

[code] The F dispatch compares only ADE and ADS, at T `0x76978-0x76994`. FANX takes the non-match branch to `0x76730`. No operands are parsed, no command state is written, and no wait is installed. The supplied executable requests no visible or audible effect from this spelling.

### Mahoyo Switch

[knife] Knife reads Mahoyo's Switch dispatch as dropping FANX too, so it falls through to the default case and costs nothing.

## Steam build

[code] The compiler recipe accepts only the literal shapes `(1,0,0)` and `(1,0,0,0)`. It supplies six stack values and emits opcode `0x201` (H `_FANX:0`, `_FANX:1`).

[code] Registration is at S `0x1401066d2-0x1401066e0`, and it binds handler S `0x1400ff8e0`. The handler moves the operand stack cursor back by five cells. It does not read their values, returns 0 and creates no fade task (`0x1400ff8e0-0x1400ff911`).

## Differences

[inferred] Treating FANX as an asynchronous transition would be unsupported. Both inspected paths do no transition work (T `0x76994`; S `0x1400ff8e0`).

[code] The compiler accepts two literal shapes, although the Steam handler ignores the values (H `_FANX:0`).

## Unverified

- Scheduler-boundary effects of no-op commands like this one have not been measured. [inferred]
