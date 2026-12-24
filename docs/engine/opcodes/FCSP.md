# FCSP

Stops the focus-line overlay that FCLN started. On the Switch build, the overlay fades out over the time in operand 0 (milliseconds), and at 0 it stops at once. The Tsukihime scripts use it 31 times. The stock Steam opcode takes no operand: it always fades over a fixed 400 ms. hunex-chs compiles a duration form to `0x25E`, which stock WoH.exe does not implement, so the compiled script will not work in an unmodified game.

Source spelling: `_FCSP()`. On the Switch build, `_FCSP(ms)` is the same statement with a duration.

## Operands

- Switch: one optional operand, the stop duration in milliseconds. Default 0. The value is truncated to 60 Hz frames. A duration of 0 stops the overlay at once. [code]
- Steam, stock: no operands. The stop fades over a fixed 400 ms. [code]
- Steam, duration form: hunex-chs compiles this to `0x25E`, which stock WoH.exe does not implement, so the compiled script will not work in an unmodified game.

## Using it

- Operand-free `_FCSP()` stops at once on Switch and fades over 400 ms on stock Steam. [code]
- The statement sets the dirty state and returns zero. It installs no wait and plays no audio. [code]
- The stock Steam stop handler does not wait for the fade to finish. [code]
- The corpus uses this command 31 times, never in scr0001 to scr0123. Example: `_FCSP();` in `scr0173`, statement 1303. [data]
- Mahoyo's FCSP takes no operand and stops over 24 frames. See Mahoyo Switch. [code]

## Switch build

[code] The handler at T `0x8f6a0` parses the duration in ms (default 0). It truncates to 60 Hz frames (`0x8f6e4-0x8f704`). It clears the saved overlay type at `+0x19a9`, then calls `0x83bc0(0, frames)` at `0x8f728`.

[code] Zero frames stops immediately through `0x83d08`. A nonzero count schedules a fade. With zero frames, `0x83d08-0x83d30` zeros the level and phase.

[code] Startup order: T `0x8f70c` calls `0x5ecd0` before `0x8f728` calls the stop driver.

[data] Seen in a Switch capture of type 4 (scr0173, after its outgoing transition). The frozen rays stay in an outgoing-image crossfade of about 0.93 s.

### Mahoyo Switch

[code] The Mahoyo handler (W `0x6e940`) reads no operand. It clears the saved overlay type and calls W `0x65960(0,0x18)`, a stop over 24 frames. [knife] Knife gives the same 24-frame stop for Witch on the Holy Night.

## Steam build

[code] Stock opcode `0x3a1`, handler S `0x140106670`. It writes the overlay stop request with a fixed 400 ms fade. The stock build has no operand, so the duration cannot be passed.

[code] The task copies the request at S `0x14014aa68` and S `0x14014f8f0`. It compares elapsed milliseconds at `0x140151d88-0x140151e10`. Steam consumes its queued stop at S `0x14014aa46-0x14014aa84`. S `0x14014f8f0` enters task state 3. A zero duration reaches S `0x140151ed1`, which destroys the nodes through S `0x1401511b0`.

[data] Mahoyo's Steam scripts use the matching opcode once. This is native usage, not proof of Tsukihime compatibility.

### Outgoing image and capture

[code] Native capture takes the outgoing image at S `0x140147cf6` with a ceiling of `0x57ff`. The focus nodes sit at `0x5831`, above that ceiling, so the native outgoing capture leaves them out. [inferred] A stock Steam stop therefore drops the frozen rays from the outgoing image.

[code] The message-window backdrop nodes are at priorities `0x5a00` and `0x5a01` (S `0x1400fc4b6` and `0x1400fc453`). Glyph nodes start at `0x5a02` (S `0x1401577c7`). The outgoing capture happens at transaction state 4, before state `0xf` consumes the window tween at S `0x14014ab9e-0x14014abde`.

[code] Outgoing fade clock: the outgoing worker S `0x14014c840` starts its clock at `0x14014c925-0x14014c94f`, after dependency polling at `0x14014c87d`. Elapsed time and the duration comparison are at `0x14014ca07-0x14014ca80`. With no transition resource, it writes linear outgoing alpha at `0x14014cb68-0x14014cb7f`.

## Differences

[code] A stock operand-free Steam stop fades over 400 ms. Switch clears at once. [code]

[inferred] For positive durations, Steam's millisecond timer and Switch's 60 Hz frame quantisation can differ by a sub-frame boundary.


## Unverified

- Positive-duration fade timing on Steam is not measured. Operand-free stop timing is measured only for type 4.
- Skip and load behaviour during a fade is not checked.
- New messages that arrive during a crossfade are not checked.
- Other typed scenes are not checked against Switch. The composition check covers one type-4 case only.
- A positive duration on Switch (for example `_FCSP(2000)`; one Tsukihime script passes 2000) has not been compared with a capture.
