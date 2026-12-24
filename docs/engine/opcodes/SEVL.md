# SEVL

`_SEVL` ramps the volume of a sound effect (SE) channel to a target over a duration. The sound keeps playing while it ramps, so a script uses it to swell or duck a looping effect. The stock Steam opcode is `0x196`.

Source spelling: `_SEVL(0,,,,`001:3000,,`017:30)`.

## Operands

| Position | Meaning | Allowed values and default |
|---|---|---|
| 0 | Channel | Signed. Switch reduces it modulo 20. Steam takes a 32-bit value and bounds it against the SE record count. [code] |
| 1 to 4 | Unused fields | Left empty in the corpus. Steam discards two of them (the compiler pushes zeros for these). [code] |
| Tag 001 | Ramp duration | Milliseconds (the corpus example `001:3000` is three seconds). Switch reads it as signed 16-bit and Steam as a dword. A Steam value of zero or less is set to 1. [code] [data] |
| Tag 017 | Target volume | 0 to 100. Switch clamps to that range. Steam stores the raw value, with no clamp. [code] |
| Tag 068 | Delay | Deferred start of the ramp, in milliseconds. Steam default 0. Steam stores the raw value. [knife] [code] |

## Using it

- [code] A ramp does not stop the sound. It moves the channel's volume from where it is now to the target over the duration.
- [code] Neither the ramp nor a deferred delay yields the script, on either build.
- [knife] If the channel has a queued SEPL, an SEVL sets that start's volume to the target and does nothing else.
- [data] 1,285 uses in the corpus. Every one has tags 001 and 017. Forty also have tag 068.

## Switch build

T addresses are offsets in the Switch module `main.bin`.

[code] Handler T `0x6a9c0` searches the tags. Tag 068 queues action 3 through `0x65fe0` (`0x6ac70` to `0x6acf8`). An immediate duration is read as signed 16-bit. The target is clamped to 0 to 100. The channel is reduced modulo 20 (`0x6ad20` to `0x6adb4`). If the channel has a queued start, the handler updates that record's volume byte (`0x6add4` to `0x6ae00`).

[code] The handler reads the volume last set for the channel and computes the ramp rate as the change in volume times 1000, divided by 60, divided by the duration. With a duration of zero or less it uses a fixed rate of 2000 instead. It then calls `0x9a8c0` with the channel and target, and stores the target as the channel's remembered volume (`0x6ae60` to `0x6aeb4`).

[code] The handler returns 0 with no playback or ramp-completion wait (`0x6aec0` to `0x6aed4`).

[code] Switch keeps one pending source action per channel. An occupied action is flushed through `0x65850` before its replacement is installed (T `0x663d4`). An immediate SEVL does not flush. It updates a queued start's volume byte, as above.

[inferred] The audible intent is an overlapping SE gain ramp.

## Steam build

S addresses are virtual addresses in the stock Steam `WoH.exe`.

[code] Opcode `0x196`, handler at S `0x140108060`. It pops six values in this order: the channel, two values that are discarded, the target, the duration and the delay. The hunex-chs recipe `_SEVL:0` supplies the discarded values as zeros and the channel.

[code] The channel is tested as an unsigned 32-bit value against the SE record count (the record array size, from `+0x330` and `+0x338` of the state block reached through the VM (the script interpreter)'s `+0x2508` pointer, divided by 0xa8). A channel at or above the count returns with no effect (S `0x140108101` to `0x140108104`).

[code] A duration of zero or less is set to 1 (S `0x1401080b8` to `0x1401080c7`). The handler then marks the channel record: the flag at `+0x00` set to 1, the flag at `+0x80` set to 1, a sentinel `-1` at `+0x84`, the target at `+0x88`, the duration at `+0x8c` and the delay at `+0x90` (S `0x140108112` to `0x140108132`). The target is stored raw, with no clamp to 0 to 100.

[code] The handler makes no calls. It returns 0 without attaching a task, so SEVL never waits (S `0x140108138` to `0x140108144`).

[data] Mahoyo has 385 calls. `raw/1_1.chs@0x1870` selects channel 5, target 40, duration 2000 and delay 0.

## Differences

[code] Switch wraps channels and modifies queued starts. Steam bounds the channel against a vector and writes the channel record. The Steam handler has no flush and no queued-start update, because it makes no calls at all.

[code] The signed 16-bit narrowing on Switch and the dword storage on Steam differ in range (T `0x6ad2c`; S `0x14010812b`).

[code] Neither build has a completion wait, so SEVL cannot be used as a completion wait for a voice or SE.

[inferred] Once the audio job takes a pending record, a later command cannot change that start on Steam, so the start keeps the timing the engine already has.

## Usage

[data] 1,285 uses in total, 148 of them early. Every use carries 001 and 017, and 40 also carry 068 (`dump/scr*.txt`). Example: `dump/scr0001.txt:1`, statement 297, character offset 5197: `_SEVL(0,,,,`001:3000,,`017:30);`. Sprite and transform setup precedes it, and compositing and another sprite follow.

## Unverified

- [inferred] Rule 3 of the Switch scheduling rules (an immediate SEVL on a channel with a pending start) has no in-game run.
- [inferred] The character-category gain path that Switch applies to SEPL's remembered category has not been traced again, so an SEVL after a group-70 SEPL may differ under the player's voice settings.
- [inferred] The narrowing difference (signed 16-bit against dword) is not checked for any corpus value, so exactness is not claimed.
- [inferred] What the Steam SE updater does with the ramp fields at `+0x80` to `+0x90` is not traced, so the Steam ramp's rate and curve are not settled.
