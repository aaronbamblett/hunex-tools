# SELS

`_SELS` shows a yes-or-no question as a system modal, and waits for the player to answer. Yes stores 1 and No stores 0 in the destination. On Switch the question is a numbered hint prompt chosen by a flag. The stock Steam build has no SELS opcode, so a Steam script that uses it needs a patched executable.

Source spelling: `_SELS(_D000,)`.

## Operands

| Position | Meaning | Allowed values and default |
|---|---|---|
| 0 | Result destination | A variable. Yes writes 1 and No writes 0. [code] |
| 1 | Second operand | Empty in the corpus. [data] |

## Using it

- [code] `_SELS` waits for the answer. The script does not continue until the player picks Yes or No.
- [code] On Switch, the question shown is the system message `0x5a6 + F027` (T `0x81150` to `0x81160`). F027 selects the question, and no authored question is demonstrated for values outside 1 to 25.
- [code] On Switch, Confirm does nothing while no button has focus (T `0x82e1c` to `0x82e24`).
- [data] On Switch, from no focus, Right focuses No and Left focuses Yes.
- [data] On Steam, Up and Down step like Left and Right. On Switch, Up always focuses No and Down always focuses Yes.
- [knife] Knife describes the prompt as a Yes/No question in the hint corner, and stores 0 or 1 in the destination.
- [data] 1 use in the corpus, in `dump/scr0529.txt`. It is not early.

## Switch build

T addresses are offsets in the Switch module `main.bin`.

[code] Creates selection mode 2 at T `0x8fcc0`, without the save-prompt gate that `_SELA` uses (F1118). The answer is stored at `0x82eac` to `0x82ec0`: No=0 and Yes=1 (the value goes to the result variable). The script waits until the player decides.

[data] The question text is the English hint prompt for segment numbers 1 to 25 (`SYSMES_TEXT_ML.DAT`, from 0x30452 to 0x30731).

[code] Focus is kept in a signed halfword, changed by the key handler at T `0x82e50` to `0x82fb0`. Masks `0x800080` and `0x200020` step left and right. A fresh press wraps around, and a repeated press stops at the end. From no focus, Right gives No and Left gives Yes. Mask `0x100010` always sets No, and mask `0x400040` always sets Yes. The vertical choice list at T `0x8189c` to `0x818f4`, `0x81978` and `0x81bc4` steps back on `0x100010` and forward on `0x400040`, so those two masks are Up and Down.

[data] In a Switch build run in an emulator: the whole story stage, logo and disclaimer included, dims to about 0.35 of its value while the modal is open. The dim and the modal's fade-in share one ramp of 167 ms. Both lift over 167 ms after either answer.

## Steam build

S addresses are virtual addresses in the stock Steam `WoH.exe`.

[code] The stock Steam build has no SELS opcode, and Steam's compiler command table has no SELS recipe. A Steam script that uses `_SELS` needs a patched executable.

[inferred] Hint choices on Steam use the ordinary choice commands, `_SELD` and `_SELR`, rather than the Switch modal.

[data] Mahoyo contains 423 SELR and 100 SELD opcodes in 250 dumped CHS files. These are ordinary choices, not a hint-system command.

## Differences

[inferred] Ordinary message processing can affect voice, window and click state differently from the Switch modal, so the placement, timing and backdrop of the two prompts have not been compared.

[data] Switch's and Steam's Up and Down keys differ (see Using it).

## Mahoyo Switch

- [knife] Knife reports that its Witch on the Holy Night build does not implement `_SELS`.
- [inferred] The October dispatch scan lists no Witch dispatch for this command. That scan was not re-run here.

## Unverified

- [inferred] Controller input, and key auto-repeat on Switch, have not been checked.
- [inferred] A SELS that starts while a dialogue window is still open has not been checked. On Switch, the dialogue window closes before the SELS in the corpus.
- [inferred] Unfocused confirmation, both answers, repeated cancel, mouse focus, text wrapping, busy initialisation, task destruction, save and load, and the windows and audio beneath the modal still need comparison with a Switch build run in an emulator.
