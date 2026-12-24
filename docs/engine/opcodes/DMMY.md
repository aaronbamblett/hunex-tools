# DMMY

DMMY is a dummy statement. It looks like a flag write, but the Switch engine ignores it: it does not read the operands, change a flag, draw, play sound or wait. It uses only a little of the interpreter's per-scene statement budget. Scripts should not rely on it for anything.

No stock Steam opcode exists for DMMY, and the Steam build has no DMMY recipe. There is no Steam behaviour to reproduce, so do not expect the operands to take effect on either build.

Source spelling: `_DMMY(F823,1)`.

## Operands

| Position | Written as | Meaning | Effect |
|---|---|---|---|
| 0 | `F823` | Flag-looking name in the corpus | Never read on Switch [code] |
| 1 | `1` | Flag-looking value in the corpus | Never read on Switch [code] |

Any operands are ignored, so there are no defaults.

## Using it

Example: `_DMMY(F823,1);` does nothing on Switch. It must not be turned into a flag write.

- On Switch the operands are never read, so the flag named in the statement keeps its value [code] (T `0x2355d6`, `0x76730`).
- Lowering the operands to a real flag write would add state changes that Switch does not make [inferred].
- Removing the statement also removes its share of the 1,000-statement yield budget. No script depends on that budget in a way that has been shown [inferred] (T `0x76738`).

## Switch build

[code] DMMY is an undispatched no-op. The first-letter D table entry at T `0x2355d6` leads to the unknown-command path at `0x76730`. The engine does not parse the operands, write the apparent flag, draw, play or install a wait. The statement counts toward the generic interpreter budget. When the count reaches 1,000 the interpreter yields through the same exit as NOP_ (`0x76730–0x7673c`) [code].

### Mahoyo Switch

[code] The Switch build of Witch on the Holy Night also sends the D entry to its unknown-command path, at W `0x57508`, which increments the statement counter and continues. The corpus has no DMMY statements in that game, so the command is not used there [data].

## Steam build

[code] The hunex-chs recipe table has no DMMY recipe, so the Steam build has no instruction that reproduces DMMY's absent effect.

[data] The Mahoyo source inventory has no DMMY statements. The raw Steam dump has no DMMY-specific opcode to count, and generic assignments must not be attributed to DMMY operands.

## Differences

[code] The operands can look like WKAD or WKST writes. They are never executed on Switch (T `0x2355d6`, `0x76730`).

[inferred] Removing the statement also removes its share of the budget. No authored dependency on that budget has been shown (T `0x76738`).

## Usage

[data] 75 lexical occurrences in the Tsukihime corpus, of which 59 are early (`dump/scr*.txt:1`). Example: `dump/scr0082.txt:1`, statement 3613, `_DMMY(F823,1);`, after WTTM and before additional dummy C resets and a ZD marker.

## Unverified

[inferred] The statement's share of the interpreter's yield budget is not measured.
