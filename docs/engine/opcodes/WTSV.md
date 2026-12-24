# WTSV

A save-related spelling that does nothing on either build. It takes no operands and waits for nothing. Do not expect an autosave wait from it: the wait in the sequence belongs to the `_WTTM` after it. Stock Steam has no compiler recipe or opcode for it, so a script that uses it needs a rewrite to compile on Steam. [inferred]

Source spelling: `_WTSV()`.

## Operands

None. The statement takes no operands on the Switch build. [code]

## Using it

- On Switch, the statement is not recognised and dispatch continues at once. It evaluates no operands and writes no state. [code]
- On Steam, there is no recipe and no opcode, so the statement has no stock meaning. [code]
- The corpus uses this command 28 times, 6 of them in scr0001 to scr0123. The usual neighbours are `_SELA` before and `_WTTM` after (26 uses). [data]
- Example: `_WTSV();` (scene 4, statement 57), between `_FADS` and `_WTTM`. [data]
- Mahoyo has no count for this command: raw CHS dumps cannot count a command that lowers to no opcode. [data]

## Switch build

[code] The W-family comparisons at T `0x7805c-0x78078` do not recognise WTSV, and dispatch continues at `0x76730`. No save-completion predicate is polled, and no window, audio or wait state is installed.

### Mahoyo Switch

[knife] Knife reads Mahoyo's Switch dispatch as dropping WTSV, so it falls through to the default case.

## Steam build

[code] There is no WTSV recipe in the compiler's command inventory (H `recipes_data::COMMANDS`), and no matched opcode or handler.

[inferred] The Switch engine's no-op continuation is the only evidence for this command's behaviour. It is not evidence of a Steam save wait.

## Differences

[inferred] Its placement after `_SELA` must not be taken to mean an autosave completion wait. The following `_WTTM` is a separate command with its own timing (T `0x7805c-0x78078`).

## Unverified

- Whether a save or autosave wait occurs at scr0004 statement 57. No Switch trace of that statement has logged save activity across `_WTSV` and the following `_WTTM`. [inferred]
- No Switch trace has logged save activity across this statement. Any save wait seen there belongs to its own command.
