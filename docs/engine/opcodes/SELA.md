# SELA

`_SELA` asks the player whether to save progress. A Yes answer opens the Save screen and holds the script until it closes. A No answer carries on. On Switch the prompt is a system modal with No and Yes. The stock Steam build has no SELA opcode, so a Steam script that uses it needs a patched executable.

Source spelling: `_SELA(_D000,)`.

## Operands

| Position | Meaning | Allowed values and default |
|---|---|---|
| 0 | Result slot | Given as `_D000` in the corpus. On Switch, mode 3 does not write it. [code] |
| 1 | Second operand | Empty in the corpus. [data] |

## Using it

- [code] A Yes answer opens the Save screen, and the script waits until that screen closes. It is not an autosave request.
- [code] The prompt is shown only while the F1118 flag is zero. Once F1118 is set, `_SELA` does nothing on Switch.
- [data] 26 uses in the corpus, 5 of them early (`dump/scr0035.txt`, `dump/scr0060.txt`, `dump/scr0081.txt`, `dump/scr0109.txt`, `dump/scr0116.txt`).
- [knife] The prompt asks "Save your progress?". Yes opens the save screen.

## Switch build

T addresses are offsets in the Switch module `main.bin`.

[code] The call form supplies `_D000` and an empty operand. Mode 3 does not write `_D000`. The predicate at T `0x832c0` returns true when F1118 is zero (the halfword at `+0x8bc` from the script-variable base `0x1251b5a`). Only a zero flag opens the two-option save prompt at `0x8fdf0`. Initialisation loads system message `0xd8` (`0x810cc` to `0x810f0`). T `0x8ff0c` calls `0x832b0(1)` to set F1118 before the interaction finishes.

[data] System message `0xd8` asks whether to save progress.

[code] Yes prepares the Save screen at `0x82058` to `0x8206c`, opens it through `0x820b0` and then `0x51470`, and waits through `0x51fc0` at `0x820b8`. The interaction is a decision and save-screen barrier. It is not an autosave request.

[inferred] Sound during the prompt is not established.

## Steam build

S addresses are virtual addresses in the Steam `WoH.exe`.

[code] The stock compiler command table has no SELA recipe. The engine has a callable Save entry at S `0x1400fb8b0`, with a flag argument. It sets the open-state byte at `0x140596fc4` to 1 and increments the scheduler pause count of the VM (`0x1400fb921`). Its return codes are 0 for a new open, 2 for a pending open and 1 when another screen state blocks it.

[code] The pause count stalls the calling VM. The main update reads `0x1405aae78` at `0x1400e848e` to `0x1400e84a2` and skips the VM body while it is nonzero. A script therefore stays suspended while the Save screen is open.

[data] Mahoyo's dumped scripts use only the ordinary SELR and SELD choice commands (423 and 100 instructions). No script calls the native Save entry, so the Save prompt is not a stock script feature on Steam. [inferred] Steam scripts reach the Save screen only through the game's own menus.

## Differences

[code] On Switch, the Yes answer opens the Save screen and waits for it. On Steam, the same wait comes from the paused VM described above.

## Mahoyo Switch

- [knife] Knife reports that its Witch on the Holy Night build does not implement `_SELA`.
- [inferred] The October dispatch scan lists no Witch dispatch for this command. That scan was not re-run here.

## Unverified

- [inferred] The Save-completion path and the script's resume after it, on both builds.
- [inferred] The F1118 flag's effect when the prompt is reached through scene selection has not been checked.
- [inferred] A Switch build run in an emulator of the Save screen has not been compared with Steam.
- [inferred] The input that closes the Steam Save screen has not been isolated.
