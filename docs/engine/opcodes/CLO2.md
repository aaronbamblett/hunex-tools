# CLO2

Resets and closes the message window at once, and hides the text on it. It takes no operands. Switch closes the window immediately and the script continues. On Steam the close runs as a task, and the statement waits for it. Stock Steam opcode `0x151` exists, and the compiler recipe emits it with no operands.

Source spelling: `_CLO2()`.

## Operands

None. The statement takes no operands on either build. The Steam handler pops none, so it reads no value from the script stack. [code]

## Using it

- On Switch, the next statement does not wait for a fade. The dispatch ends at this statement, so the next one runs on the following frame. [code] [knife]
- On Steam, the statement attaches a close task and returns 1, so the script waits for it. [code] [inferred] The task's exact completion rule is not fully traced.
- On Steam, if the dword at S `0x1405aaee0` is nonzero, the handler does not attach a task and returns 0, so the script does not wait. [code] [inferred] The meaning of that dword is not settled.
- On Switch the statement plays no audio. [code]
- Switch removes the window in a single frame, and sets the variable F1103 to 1, which hides the text until the next message. [knife]
- The corpus uses this command 5 times, 2 of them in scr0001 to scr0123. The usual neighbours are `_WNTY` before and `_WKST` after. Example: `_CLO2();` (`scr0000`, statement 29). [data]
- Mahoyo's Steam scripts use the matching opcode 157 times. [data]

## Switch build

[code] The operand-free dispatch at T `0x7c32c-0x7c354` calls the reset helper `0x54c70(1)`. It clears the open-word through `0x2f340(0)`, writes alpha zero through `0x2f350(0)`, and clears a global halfword at `0x3517b8`. It then sets suppression at `+0x89e` (F1103, text hidden [knife]) to 1 at `0x7c3b8`.

[code] The statement returns the next statement at `0x7d00c` and installs no fade-completion wait. The window and text close at once.

## Steam build

[code] Opcode `0x151`, registered at S `0x1400e777d`, handler at S `0x14010b280`. The same handler is registered for opcode `0x158` (`_WNTY`, see that page), and it does not read the opcode, so both opcodes run identical code. [code]

[code] The handler pops no operands. It sets window request fields: `+0x2a0` and `+0x2cc` to 1, the eight bytes at `+0x2a4` to 1, `+0x2d4` to -1, `+0x2d8` to 0 and `+0x2e0` to 0x10001 (S `0x14010b29e` to `0x14010b2d0`).

[code] It then builds a 0xa8-byte task (S `0x14010b2da` to `0x14010b301`) and sets five stage values in the task at `+0x58` to `+0x68`: 8, 4, 3, 6 and 5 (S `0x14010b328` to `0x14010b344`). The task is stored in the interpreter's `+0x24e8` slot only if that slot is empty. The handler returns 1, so the script waits (S `0x14010b386` to `0x14010b397`).

[code] The fast path runs when the dword at S `0x1405aaee0` is nonzero (S `0x14010b351` to `0x14010b357`). The handler then clears two words in the object at the task's `+0x38`, calls the task's first method once, and returns 0 with no task attached (S `0x14010b359` to `0x14010b385`).

[code] The task is constructed by `0x14015b390` and updated by `0x14015b680`. The updater reads elapsed time, the engine and window state, and the resource state. This is more than an immediate state write.

## Differences

[code] Switch resets its own window immediately. Steam sends the close request through its task, and the statement waits for it. [inferred] Visible reset parity is therefore not established. CLO2 is a different command from CLO3.

## Unverified

- Visible reset parity, meaning whether the window and text reset on Steam the same way as on Switch. Compare window reset and next-statement timing in both engines (T `0x7c334`; S `0x14010b280`). [inferred]
- Stale glyphs: no corpus route calls CLO2 while a message page is on screen, so a stale-glyph reset has no observable case (residual, not player-visible). [inferred]
- The task's completion rule (S `0x14015b680`) is not fully traced. [inferred]
- The meaning of the dword at S `0x1405aaee0`, which selects the fast path, is not settled. [inferred]
