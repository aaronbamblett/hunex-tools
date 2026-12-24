# CLO5

Opens the message window at once and fades the text in over a duration. The script continues without waiting for the fade. [knife] Knife reads the window as coming up at full alpha at once, with the content fading in. It is the opening partner of `_CLO4`. On stock Steam, `_CLO5` compiles to a different opcode (`0x154`). The timed opening is opcode `0x153`, which the Steam side calls CLO6.

Source spelling: `_CLO5(2000)`.

## Operands

| Position | Meaning | Values and notes | Default |
|---|---|---|---|
| 0 | Duration | Milliseconds. Switch uses a slope of 16.666666 divided by the duration. Zero or negative opens at once on Steam. [code] | not stated |

## Using it

- The statement installs no wait on either build. The next statement runs during the opening. [code] The dispatch ends at this statement, so the next one runs on the following frame. [knife]
- On Switch, the opening runs at a slope of 16.666666 divided by the duration. [code]
- On stock Steam, `_CLO5` compiles to opcode `0x154` with remapped modes. That is not the timed opening. [code]
- Mahoyo's Steam scripts use the timed-opening opcode `0x153` (CLO6) 12 times. [data]
- The corpus uses this command 596 times, 100 of them in scr0001 to scr0123. The usual neighbours are `_WTTM` before and `_WTTM` after (272 uses). Example: `_CLO5(2000);` (`scr0003`, statement 164), between `_WNTY` and `_WTTM`. [data]
- In the corpus, durations are nonnegative and run from 0 to 3000. [data]

## Switch build

[code] The handler at T `0x7c450-0x7c4e0` parses an optional duration. It forces zero in alternate mode. It then picks an opening target and slope from the current transition state.

[code] The shared path at `0x7c73c-0x7c770` writes target 1 at `0x125a510` and the slope at `0x125a514`. It clears message suppression at `+0x89e` (F1103, text hidden [knife]), sets the window alpha and open state through `0x2f350` and `0x2f340`, and returns the next statement. A positive duration uses 16.666666 divided by the duration.

[knife] The value at `0x125a510` is the brightness of the window's content (the text and the click icon). It is separate from the window's own alpha.

[code] There is no completion wait.

### Mahoyo Switch

[knife] Knife reads Mahoyo's CLO5 as a text switch, not a timed opening. `CLO5(0)` hides the text across messages until `CLO5(1)` shows it again. [knife] Mahoyo's timed opening is named CLO6. [knife]

## Steam build

[code] The timed opening on Steam is CLO6, opcode `0x153`, handler S `0x14010b480`, registered at `0x1400e77a1-0x1400e77b0`. It pops the duration, writes the open request flags at `+0x2a0`, `+0x2a4`, `+0x2a8` and `+0x2cc`, sets the target to `0x10000` and the easing to `0x10000`, and returns 0 (`+0x2dc` holds the duration).

[code] An already-open flag collapses a positive-duration request to zero duration. A nonpositive duration writes the same open request with start -1 and leaves the duration field unchanged (`0x14010b49c-0x14010b54e`). [code] The start is -1 when the window is already open and 0 otherwise.

[code] Stock `_CLO5` on Steam compiles to opcode `0x154` with remapped modes (H `_CLO5:0`, `_CLO5:1`, `_CLO5:2`, `_CLO5:3`). That is a different operation.

## Differences

[code] A Switch timed-open call passed to the stock Steam `_CLO5` does not keep its timed-open meaning, because it compiles to `0x154`.

[inferred] Reopening partway through a close may differ on Steam. Steam's open flag at `+0x14c` is still set during the close, so the reopen snaps to full alpha rather than ramping from the live alpha (S `0x14010b4aa-0x14010b4b5`).

[data] In the corpus, no reopen pair runs over a window with a backdrop. Every reopen sits on the bare-text window, so this difference has no player-visible case there. [residual, not player-visible]

## Unverified

- The alpha curve after a partial close, and the continued execution through the opening. Replay scr0003 statement 164 from closed and partly closing states. Compare the alpha curve, the release of message suppression and the next statement's timing with Switch (T `0x7c750`; S `0x14010b480`). [inferred]
- The Switch state-dependent branches of the opening (T `0x7c450-0x7c4e0`) are not compared with Steam. [inferred]
