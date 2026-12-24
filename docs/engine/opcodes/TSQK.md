# TSQK

TSQK is not a Tsukihime or Mahoyo script command. It is a name the public compiler, hunex-chs, uses for one generator call, and it is not written in script text. Compiled scripts that use it need an executable that implements opcode `0x273`. Stock WoH.exe does not implement it, so a script that calls it will not work in an unmodified game.

Source spelling: `_TSQK(...)`, with up to 11 operands.

## Operands

| Position | Meaning | Unit or values | Default |
|---|---|---|---|
| 0 to 10 | Generator fields | Passed through as written. The meaning is set by the effect the generator starts (see SQK2, SHK2 and SSW2). | Missing fields are filled with 0 |

## Switch build

[code] Not applicable. TSQK is not a Switch command.

## Steam build

[code] hunex-chs compiles `_TSQK` to opcode `0x273` (recipe `_TSQK:0`, which accepts 0 to 11 operands). The compiled statement is a call to `0x273`.

[code] Stock WoH.exe does not implement opcode `0x273` (see the opcode table in the Steam build notes).

## Differences

[code] Not applicable. There is no Switch counterpart.

## Unverified

Nothing else is open on this page.
