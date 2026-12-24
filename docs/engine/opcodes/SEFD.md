# SEFD

`_SEFD` fades out a sound effect (SE) channel over a duration, or stops it at once when there is no duration. A script uses it to end a looping effect or to let a cue die away. The stock Steam opcode is `0x195`, and the Steam form has no all-channel case, so `_SEFD(-1,...)` does nothing on Steam.

Source spelling: `_SEFD(1,,,`001:2000)`.

## Operands

| Position | Meaning | Allowed values and default |
|---|---|---|
| 0 | Channel | Signed. Switch reduces it modulo 20, and -1 means all channels 0 to 19. Steam has no all-channel form: it takes a 32-bit value, and -1 fails the record-count test and does nothing. [code] |
| 1, 2 | Unused fields | Left empty in the corpus. Steam's compiler pushes one 0 for them, and the handler throws it away. [code] |
| Tag 001 | Fade duration | Milliseconds. Switch reads it as a signed 16-bit value, and Steam as a dword. Zero or absent stops the channel at once. [inferred] |
| Tag 068 | Delay | Milliseconds before the fade starts. Steam default 0. [knife] |

## Using it

- [code] On Switch, `_SEFD(-1,...)` fades every channel from 0 to 19. [knife] Each channel's queued SEPL is dropped first.
- [code] On Steam, `_SEFD(-1,...)` does nothing. The channel is out of range, so the handler skips its writes and returns. Scripts for the Steam build must name each channel.
- [code] A duration of 0 or none stops the channel at once on Switch, and does not fade.
- [code] Neither the fade nor a delayed start yields the script.
- [code] Tag 068 queues the fade rather than running it at once.
- [knife] A delayed `_SEFD` waits `(3 x ms + 49) / 50` frames, and a delay from -32 to 0 gives one frame.
- [inferred] A fade is meant to take the channel to silence and stop it. It does not wait for the sound to end on its own.
- [data] 3,516 uses in the corpus, 503 of them early. 583 carry tag 068. 1,266 uses (164 of them early) name channel -1. Example: `dump/scr0001.txt:1`, statement 117, character offset 2080: `_SEFD(1,,,`001:2000);`. Page setup precedes it, and two SE starts follow.

## Switch build

T addresses are offsets in the Switch module `main.bin`.

[code] Handler T `0x6aee0` searches the tags (tag 001 at `0x6b200`) and reads the channel by position at `0x6b23c`. The channel is reduced modulo 20. A negative result selects all channels 0 to 19 (`0x6b248` to `0x6b2c0`). The handler cancels a queued start where appropriate. For a positive duration it calls the fade at `0x9a830(channel, duration)`. Otherwise it calls the stop at `0x9a7a0`. It then clears the remembered id and volume state and returns 0 (`0x6b2ec` to `0x6b350`, `0x6b29c` to `0x6b2b4`).

[code] Tag 068 routes to deferred action 2 through `0x65fe0` (`0x6b1a0` to `0x6b1fc`). Neither the deferred path nor the fade yields the VM (the script interpreter) (`0x6b33c` to `0x6b34c`).

[code] The fade at T `0x9a830` sets the rate to the volume times 1000 divided by 60 and then divided by the duration, with target 0 and state 2 (`0x9a844` to `0x9a88c`). The duration is in milliseconds. The volume therefore falls by a constant step on each 60 Hz frame and reaches zero after the duration. The volume is in the record's own units.

[code] The per-frame ticker at T `0x65c30` subtracts its argument from each stored 16-bit delay (`0x65c60` to `0x65c68`). At 0 or below, it calls the flush at T `0x65850`, which runs action 2 for SEFD (`0x65cc8` to `0x65cd0`). [inferred] The unit of the argument is the caller's tick unit. The caller is not read.

## Steam build

S addresses are virtual addresses in the stock Steam `WoH.exe`.

[code] Opcode `0x195`, handler at S `0x140107fb0`. The handler takes four values off the stack: the channel, an unused value it throws away, the fade duration and the delay.

[code] The channel is tested as an unsigned 32-bit value against the channel record count. The count is the record array size (from `+0x330` and `+0x338` of the state block reached through the VM's `+0x2508` pointer) divided by 0xa8. A value at or above the count skips the writes and returns (S `0x140108024`, `0x140108027`). A negative channel, such as -1, is above the count, so it does nothing.

[code] On a valid channel the handler sets the record's `+0x00`, `+0x70` and `+0x74` to 1, stores the duration at `+0x78` and the delay at `+0x7c` (S `0x140108035` to `0x14010804d`). It returns 0 (S `0x140108053`), so SEFD never waits.

[code] The `_SEFD:0` recipe in hunex-chs pushes the delay (0), the duration from tag 001, a 0, then the channel. `_SEFD:1` does the same with the delay from tag 068.

[code] The fade start at S `0x14017ab00` reads a 64-bit millisecond clock, stores the start time and an end time (start plus the duration), copies the current multiplier into the ramp's start value, sets the target to 0 and sets the ramp's active flag (S `0x14017ab17` to `0x14017ab68`). The ramp stepper at S `0x14017d300` interpolates linearly from the start value to the target between the start and end times, truncates to an integer and writes the result to the multiplier at `+0x68`. When the time passes the end, it clears the active flag.

[data] The volume number falls in a straight line, but the loudness does not. The engine turns the number into decibels (S `0x14017ce00`, scale constant 3322.0 at S `0x1401fa0f0`), so amplitude follows the volume number to the power 1.661. A recorded one-second fade matched that curve to within 0.07 dB.

[data] Mahoyo has 3,071 calls. `raw/1_0.chs@0x62a8` uses channel 0, duration 5000 and delay 0.

## Differences

[code] Switch's negative channel fades every channel. Steam does nothing, so a `_SEFD(-1,...)` script leaves every sound effect playing on Steam.

[inferred] Switch reads the fade duration as a signed 16-bit value. Steam stores the popped value as a dword, with no clamp (S `0x140108049`).

## Unverified

- [inferred] The unit of Switch's deferred delay argument. Knife reads it as milliseconds.
- [inferred] How Switch turns the volume number into loudness, so the shape of the fade may differ between the builds.
