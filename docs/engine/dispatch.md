# Switch script dispatch

The Switch engine finds the handler for a script statement by its name, not by a number. A statement such as `_STCP(...)` is matched letter by letter inside the main dispatcher, and the matched code runs that command's handler. This page explains that match, so a modder can tell whether a command runs on the Switch, and why an unknown name does nothing.

## What you can do with this

- Check whether a four-letter name has any effect on the Switch build. Some names are read from the scripts and then ignored.
- Work out why a statement has no visible effect. An unknown name is skipped without a message.
- Find the code that handles a command, using the method in "Finding a command's handler".
- See which commands end a frame's run of statements, and so pause the script for that frame.

## Switch build

### The main dispatcher and its first-letter table

Each dispatch pass starts the same way. It scans the statement text for the first `_`, then checks that the next letter is in the pass's letter range. It packs the next three characters into one 24-bit value, with the first character in the top byte. For `_STCP` the first letter is `S` and the packed value is `TCP`. The first letter then selects a case through a table of 26 halfword entries. Each entry is scaled by four and added to a base address, and the code branches there. [code]

The main dispatcher starts at T `0x766b0` and W `0x57490`. The first-letter table is at T `0x2355d0` with base T `0x76720`, and at W `0x2612aa` with base W `0x574f8`. Following the table gives the `J` case at T `0x76e24` and W `0x579ac`, which is the `_JUMP` handler. The `K` case exists only in Witch, at W `0x57a20`. [code]

### How a letter's case matches the rest of the name

A letter's case compares the packed three characters, and a case can use one of several forms:

- A tree of equality compares, which is the usual form.
- Codes that contain `_`, such as `END_`, `IF__`, `NOP_` and `RTM_`. Their packed forms are `ND_`, `F__`, `OP_` and `TM_`.
- A range switch on the packed value, used for some command families.
- Constants held in registers or on the stack, compared later without an immediate.
- Names that share a packed value under different first letters. `ATSV` and `WTSV` both pack as `TSV`, and the first letter tells them apart. [code]

The packed form for `_NOP_` is `OP_` (`0x4f505f`). `_SNX4` packs as `NX4`, and its constant (`0x4e5834`) appears in the Witch main dispatcher at W `0x58ed0` but not in the Tsukihime one. [code]

### Unknown names

A letter whose case finds no match goes to the unknown-command path. In the main dispatcher this path only counts the statement and moves on to the next one (T `0x76730`, W `0x57508`). Nothing else runs, so the statement has no effect. [code]

`_NOP_` is different. It branches to the yield exit (T `0x7d00c`, W `0x5fb68`), so it ends the current run of statements for the frame. [code]

Knife's notes add that the Tsukihime engine ends the frame's run of statements after `CLO2` to `CLO5`, `MSAD`, `WTTM`, `STCF`, `NOP_`, `END_`, `TOMW` and a jump to another scene. In Witch, `CLO4` does not end the run. [knife]

### Other passes

Each game has three more passes and a label scan, which use the same front end. Only the main dispatcher runs command effects. The entry points are:

| Pass | Tsukihime (T) | Witch (W) |
|---|---|---|
| Main (runs effects) | `0x766b0` | `0x57490` |
| Pass 2 | `0x6f110` | `0x4fd60` |
| Pass 3 | `0x74860` | `0x55680` |
| Pass 4 | `0x57800` | `0x39340` |
| Label scan | `0x7fe20` | `0x62db0` |

The other passes do not run command effects. [code]

Knife describes a look-ahead that runs after each dispatch. It reads up to 24 commands ahead and queues the images they name for loading, so a picture is often ready when its command runs. `_FANX` is read by this look-ahead only to preload. [knife]

## Steam build

The Steam executable does not match names. Each command is stored as a numeric opcode, and the executable keeps one handler for each opcode. The opcode numbers are listed in [../formats/opcodes.md](../formats/opcodes.md), the bytecode layout in [../formats/chs-format.md](../formats/chs-format.md), and the command index in [README.md](README.md). [code]

## Differences

- The Switch build matches a name, and an unknown name does nothing. The Steam build works from a number, so a script needs the right opcode to reach a handler. [code]
- A name that the Tsukihime dispatcher does not match, such as `_SNX4`, is skipped, while the Witch dispatcher matches it. [code]
- Tsukihime's scripts use seven names that its engine skips: `DMMY`, `FANX`, `IFNX`, `SNX4`, `STQK`, `TRPY` and `WTSV`. Mahoyo's use five: `FANX`, `IFNX`, `SPAB`, `SPIA` and `TRPY`. [code]

## Finding a command's handler

Searching the code for a comparison with the packed name finds only the first form above. To cover all of them, run the dispatcher in a small AArch64 emulator with the name in the statement buffer, and see whether its branch avoids the unknown-command path. The "Tsukihime Switch" and "Mahoyo Switch" columns in the [command index](README.md#command-index) come from doing that for every name. [code]

## Open questions

- [inferred] Pass 2 is probably the look-ahead that knife describes, because it is the only pass that recognises `_FANX`. What passes 3 and 4 do is not known.
