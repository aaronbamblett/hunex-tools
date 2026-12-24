# END_

END_ ends the current script and restores the continuation saved for it. Knife reads the result as the end of the story: it stops the sounds, fades to black and returns to the title screen, or to the gallery in a replay [knife]. It takes no operands and shows nothing by itself.

On Steam, END_ is opcode `0x12C`, which uses the same handler as the return statement RTM_ (opcode `0xF4`). On Steam the two statements behave alike. On Switch they differ, as described under Switch build.

Source spelling: `_END_()`.

## Operands

None.

## Using it

Example: `_END_();` as it appears in the corpus, after `_RTM_();`. In the corpus it is not reached (see Usage).

- On Switch, END_ restores the continuation saved in `0x1354e98` and then yields [code] (T `0x7c828–0x7c854`). RTM_ does not restore it [code] (T `0x7c870–0x7c880`).
- On Steam, END_ and RTM_ both return status 3, which removes the script from the scheduler [code] (S `0x14007ddd0`).
- END_ has no duration or playback-completion test of its own [code] (T `0x7c84c`).

## Switch build

[code] END_ is an operandless end-of-script control, dispatched at T `0x76954` to `0x7c59c`. If the pending byte at `[0x3519d8]` is set, it returns a null continuation and yields (`0x7c5a0–0x7c5b0`). Otherwise it finalizes the active state when that is needed, calls teardown `0x5eb20`, restores the saved continuation from `0x1354e98`, sets execution state **1**, and yields (`0x7c828–0x7c854`; shared state store `0x7d008`).

[code] RTM_ differs. It sets state **2** after the teardown, instead of restoring the saved pointer (`0x7c870–0x7c880`). Cleanup can change the audio and image state. END_ has no separate predicate that waits for playback to finish.

[knife] Knife ends the scene with result 1 for END_ and result 2 for RTM_. Its replay-finished flag is set for RTM_ but not for END_.

### Mahoyo Switch

[code] Witch on the Holy Night dispatches END_ at W `0x57710`. A match branches to the handler at W `0x5ecdc`, and any other name falls through to the unknown-command path at W `0x57508`.

## Steam build

[code] The recipe emits opcode `0x12C` (H recipe `_END_`). It is registered at S `0x1400e76a1` to the handler at S `0x14007ddd0`, the same status-3 return handler that RTM_'s `0xF4` uses. It pops no operands and removes the script from the VM scheduler (S `0x14007e91a–0x14007e9c0`). The engine's outer scene cleanup supplies any later image or audio effects.

[data] Mahoyo has 249 `0x12C` calls in 250 raw files. Example: `raw/1_0.chs@0x7d90`, after its `0xF4` return.

## Differences

[code] Switch's END_ restores a saved continuation and sets state 1. Its RTM_ sets state 2. Steam's `0x12C` and `0xF4` return the same status 3 (T `0x7c828–0x7c880`; S `0x1400e76a1`, `0x14007a7e0`).

[inferred] Steam's handler is the same for both opcodes, so a script that relies on END_ restoring a saved continuation does not get Switch's result on Steam. The Mahoyo Switch handler has been checked only up to its dispatch.

## Usage

[data] 519 lexical occurrences in the corpus, of which 123 are early (`dump/scr*.txt:1`). All are zero-operand. 516 follow `_RTM_` immediately, and one follows `_RTMN`. In each case the return runs first, so END_ is not reached [data]. Example: `dump/scr0001.txt:1`, statement 8435, `_END_();`, after `_RTM_` at the end of the script.

## Unverified

[inferred] Whether an authored END_ restores its saved continuation on Steam, and what the caller does afterwards, is not established. No run has reached an authored END_.
