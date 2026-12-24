# SEPL

`_SEPL` starts a sound effect (SE) on one of 20 numbered channels, from a named sound. Optional tags set a fade-in, volume, pan, a delayed start and a voice group. The script does not wait for the sound, so a looping or delayed cue never blocks the script. The stock Steam opcode is `0x190`, but that opcode has no voice-group field, so tag 070 has no effect in an unmodified `WoH.exe`.

Source spelling: `_SEPL(0,1,MOON_SE03001,,`001:4000,,`017:50)`.

## Operands

On the Steam build the opcode pops seven values in this order: channel, loop, name, volume, pan, fade, delay. The compiler fills the last four from tags. The `_SEPL:0` recipe in hunex-chs, which covers the plain three-argument form, supplies volume 100, pan 64, fade 0 and delay 0. The handler applies no defaults of its own.

| Position | Meaning | Allowed values and default |
|---|---|---|
| 0 | Channel | Switch reduces it modulo 20 (T `0x6a418` to `0x6a440`). Steam takes a 32-bit value and compares it as unsigned against the channel record count. A value at or above the count does nothing. [code] |
| 1 | Loop or control | `1` allows same-id reuse on a looping channel. `0` is the normal start. Steam stores the raw value (record `+0x44`). [code] |
| 2 | Sound name | A name from the sound table. An empty name stops the channel (see Using it). Steam resolves the name through the string table, so an empty name arrives as a null pointer. [code] |
| Tag 001 | Fade-in duration | Milliseconds (the corpus example `001:800` is an 800 ms fade-in). Default 0. Steam stores the raw value (record `+0x54`). [data] [code] |
| Tag 017 | Volume | 0 to 100. Switch keeps an absent value separately. Steam stores the raw value (record `+0x3c`, and a copy at `+0x50`), and the `_SEPL:0` recipe supplies 100. [code] |
| Tag 018 | Pan | 64 is centre. Switch maps it by `(value-64)*1000/64`. Steam stores the raw value (record `+0x40`). Default 64. [code] |
| Tag 068 | Delayed start | Milliseconds. Default 0. Steam stores the raw value (record `+0x58`). [data] [code] |
| Tag 070 | Voice group | Group 1 to 19 on Switch (Config group = group number, see Voice groups). Absent means group 0, which is no group. Steam has no group operand. [code] |

Tags follow the name after empty fields (`,,`). Switch scans the tags rather than reading them at fixed positions.

## Using it

- A call returns at once on both builds, so neither a looping clip nor a delayed start blocks the script. [code]
- An empty name stops the channel, and its loop word clears. [knife]
- Loop reuse needs operand 1 set to 1, and the channel's loop flag and a live level must already be set. A looping SE already playing on its channel is left alone. [code] [knife]
- A looping SE is saved in each save record and restarted on load. [knife]
- A tag 068 start is queued on its channel and counts down in frames. The frame count is `(3 x ms + 49) / 50`, with a delay from -32 to 0 giving one frame. [knife]
- A sound starts at the end of the frame that ran its command. [knife]
- Under the fast skip, a non-looping SEPL does not play, and it stops that channel's loop. [knife]
- [code] A tagged call whose tag 001 is 2 or more never receives the group volume on Switch, because the fade-in path skips the refresh that applies it. A call without that fade gets the group volume at once. See Voice groups.
- [code] A SEPL without tag 070 clears the channel's group to 0. A later pan or loop call on that channel runs with group 0.
- [code] On Steam, tag 070 is not carried by the opcode, so group volume is not applied from the stock command.
- [data] 31 calls in the corpus name a `MIX` sound. Thirty of those names have no playable source in the Switch files, so the call is silent on Switch: the name lookup misses, and the audio entry points return for an id of -1. Nothing composes numbered suffixes or ranges. [code] [data]

## Switch build

T addresses are offsets in the Switch module `main.bin`.

[code] The handler at T `0x69f10` scans the tags rather than reading them at fixed positions. Channel is reduced modulo 20 at `0x6a418` to `0x6a440`. Operand 1 is tested for loop or reuse at `0x6a710` to `0x6a7c0`. The sound lookup at `0x900` supplies a registry id at `0x6a72c`. An empty name follows the stop path at `0x6a664` to `0x6a6b4`.

[code] Tag 001 is the fade-in duration. Tag 017 is clamped to 0..100. Tag 018 is pan. Tag 068 routes to `0x65fe0` with action 1, which schedules per-channel state. Tag 070 is read at `0x6a1d4` to `0x6a230`, `0x6a460` to `0x6a658` and `0x6a7e0` to `0x6a898`. Immediate audio uses `0x9a2c0`, or the fade-in play at `0x9a410`, then pan at `0x9a670`. The remembered volume, pan, id, loop and group are kept at state base `0x1354e58` (`0x6a724` to `0x6a984`). The handler returns 0 at `0x6a98c`.

[code] A SEPL without tag 070 takes the miss path at `0x6a884`. It clears the channel's group byte and calls `0x9a780` with group 0.

### Voice groups

[code] Tag 070 group c addresses voice group c-1. T `0x9a2c0` and `0x9a560` accept c from 1 to 19 and test bit c-1 of the enable mask at `+0x24`. The refresh path at `0x9a5b8` to `0x9a5ec` scales the gain by `vol[c-1] * master / 100`. At play time, `0x9a3a4` to `0x9a3dc` uses only the mute bit (100 or 0).

[code] The refresh at `0x9a560` is called straight after a plain play from SEPL (`0x6a92c` to `0x6a938`), from the deferred replay (`0x6578c` to `0x65798`), and from `0x5ce98` to `0x5cea4` and `0x5dc58` to `0x5dc64`. The fade-in play at `0x9a410` is never followed by a refresh. Its target volume takes only the mute bit (`0x9a4e0` to `0x9a510`).

[inferred] The refresh also multiplies by the voice master (`0x9a5d0`). The fade-in play does not. Whether that difference is audible is not established.

### Name lookup and missing names

[code] The resolver at `0x900` searches a flat table of 1,291 `char*` entries at `0x355008` (base pointer `[0x351198]`). It uses an ASCII case-insensitive, equal-length, whole-string match. It returns an index, or `0x50B` on a miss (`0x9b8`, `0x9d0`). SEPL converts a miss to -1 at `0x6a730` to `0x6a740` and stores the channel's sound id at `0x6a748`.

[code] The play paths `0x9a2c0` and `0x9a410` use helper `0x8e0`. It accepts ids through `0x50A`, maps them through `0x218360`, and returns 0 otherwise. The audio entry points `0xeb928`, `0xeb818` and `0xeb9a0` return for -1.

[data] The name table is the sound table of the BFSAR archive: entry i equals wave i+9, with the `WSD_` prefix stripped and the name uppercased. All 1,291 entries match. The archive has 16,596 streams followed by 1,300 waves, and the mapped id is `0x01000000 + 16605 + i`. Ten `MIX` names are present, at indices 1279 to 1285 and 1288 to 1290. The other 30 have no stream in the merged data.

[code] On a miss, `0x6a800` to `0x6a830` may reset the channel. The reset is gated by the u16 at `[0x3516d8]`, which points at `0x17fe3ee`. The boot value of that setting is not known. A missing cue produces no audio either way.

### Scheduling rules

[code] When a second command on a channel arrives while the first command's delayed block is still pending, Switch applies these rules.

1. A deferred SEPL, SEFD or SEVL zeroes the delay of every delayed block on the channel, so the pending action runs now (`0x663d4`, then flush at `0x65850`).
2. An immediate SEFD drops a delayed start (`0x6b308` to `0x6b324`).
3. An immediate SEVL writes its target into the delayed start's volume and makes no other call (`0x6add4` to `0x6adf0`).
4. SESP drops a delayed start and ramp (`0x79910` to `0x7994c`).
5. An immediate SEPL on a pending action clears the halfword at state `+0x458` (T `0x6a448`). [inferred] This freezes the record.

[code] Loop reuse is gated by the loop flag `+0xb4` and a live level (`0x6a778` to `0x6a7a4`). A call with operand 1 set to 0 stores `+0xb4` = 0 at `0x6a808`.

### Fade-in

[code] The fade-in play at `0x9a410` keeps the channel's volume and fades in through a separate multiplier. The remembered volume is the play volume, so a later SEVL derives its ramp rate from this sound's play volume.

## Steam build

S addresses are virtual addresses in the stock Steam `WoH.exe`.

[code] Opcode `0x190`, handler at S `0x1401075b0`. It pops seven values in this order: channel, loop, name, volume, pan, fade and delay. The name is the third pop, resolved through the string table. No group value is popped. The `_SEPL:0` recipe pushes the values in reverse and supplies the defaults listed under Operands. The handler applies no defaults and no range checks beyond those below.

[code] Channel: the handler takes the 32-bit value and compares it as unsigned against the channel record count. The count is the record array size (the difference between the array end at `+0x338` and start at `+0x330`, in a state block reached through the VM (the script interpreter)'s `+0x2508` pointer) divided by 0xa8. A value at or above the count returns with no effect (S `0x1401076b1`, `0x1401076b4`).

[code] Each command writes one channel record, at the array start plus channel times 0xa8. The writes are: flag words at `+0x00`, `+0x08` and `+0x10` set to 1; the name, converted to wide text and copied to `+0x18`; a flag at `+0x48` set to 1; volume at `+0x3c` and `+0x50`; pan at `+0x40`; loop at `+0x44`; fade at `+0x54`; delay at `+0x58` (S `0x140107839` to `0x140107a0a`). Every value is stored raw, with no clamping.

[code] A fade above 0 starts the sound at gain 0 (record `+0x4c`). Otherwise `+0x4c` takes the volume. The SE updater then asks the bank's gain wrapper for a ramp to the play volume over the fade (S `0x14014bce5` to `0x14014bd3d`, `0x14014bebd`).

[code] An empty name stops the channel. The handler sets the stop flags (`+0x00`, `+0x70`, `+0x74`) and a fade duration of 50 ms at `+0x78`, the same fields [SEFD](SEFD.md) uses, and returns early (S `0x14010776d`, `0x140107a57`). It stores no volume, pan, loop, fade-in or delay.

[code] The handler calls no audio start routine. The name is converted in two passes, a size query and then the conversion, before the record is written. The record is consumed later by the SE updater. [inferred] Nothing in the handler clears or flushes another pending block on the channel.

[code] The handler returns 0 on every path (S `0x140107a72`), so SEPL never waits.

[data] Mahoyo has 4,687 calls. `raw/1_0.chs@0x4fc0` starts SEETC02 on channel 0, loop 0, volume 100, pan 64, fade and delay 0.

[code] Voice slots: the speaker dictionary built at `0x1400351e6` to `0x1400353c2` contains only slots 0 to 14. The Config toggle and reset loops stop at 15 (`0x140033ead`, `0x14003403c`). The slider loop covers the fields at `+0xb8` to `+0xf0` (`0x140034528` to `0x140034572`).

### Mahoyo Switch

[code] The Switch build of Witch on the Holy Night dispatches SEPL at W `0x5a03c`, which calls W `0x4aba0`. The tag reads are at W `0x4afbc`, `0x4b0f0`, `0x4b148`, `0x4b420` and `0x4ae5c`. [inferred] An explicit fade of zero takes a branch that an absent fade skips (W `0x4b088`), and explicit and absent volume use different remembered-state sentinels (W `0x4b138`). Only the dispatch and the volume and delay reads were traced. Do not drop or insert tags 068 or 070 when porting a script between Switch builds.

## Differences

[code] Switch wraps channel numbers modulo 20. Steam rejects a channel at or above the record count. Switch narrows volume and durations and transforms pan. Steam stores each value raw, as a 32-bit word (T `0x6a418` to `0x6a648`; S `0x1401076b1`, `0x1401079d6` to `0x140107a0a`). An explicit zero fade and an absent volume take different Switch branches.

[code] SEPL is not a wait on either build (T `0x6a98c`; S `0x140107a72`).

[code] Switch's SEVL ramp rate uses the remembered play volume (see Fade-in). Steam's fade ramps from gain 0 (see Steam build).

[code] The Switch group-volume rule for tag 070 has no stock Steam equivalent. The stock opcode has no group field.

[code] Steam writes the channel record outright on each SEPL, delay included. A second command therefore overwrites the record's delay field, where Switch runs or drops the earlier pending block (see Scheduling rules). [inferred] Steam does not follow the Switch rules.

[data] In a Switch build run in an emulator, a delayed cue with tag 068 at 300 ms started about 0.282 s after the click that ran it, with a hard onset. The source treats the gap as inside its measurement error, so the authored 300 ms is taken as the delay. [inferred]

[inferred] Group settings, same-loop reuse, deferred scheduling and the difference between explicit and default operands must not be inferred from audible success at default values.

## Usage

[data] 14,543 calls in total, 1,543 of them early in a scene. Tag 068 occurs 3,471 times. Tag 070 occurs 19 times, all outside the early range (`dump/scr*.txt`). Example: `dump/scr0001.txt:1`, statement 72, `_SEPL(0,1,MOON_SE03001,,`001:4000,,`017:50);`. Sprite setup precedes it, and another SE start and scene compositing follow.

[data] All 31 `MIX` calls pass loop 0, so the same-id reuse branch at `0x6a788` is not taken. Of the 19 group-tagged calls, each has operand 1 set to 0 and no tag 018 pan. Pan and loop reuse at a group-tagged site have no corpus instance.

## Unverified

- [inferred] The Steam SE Config setter (S `0x140034e70`) maps its raw word through a two-branch curve. The exact mapping is not settled here, so it is not compared with Switch's linear law (T `0xabaa0` to `0xabab8`).
- [inferred] The boot value of the miss-reset setting at `[0x3516d8]` is not known. Whether a missing name stops a channel that is already playing is not known.
- [inferred] The fast-skip rule is knife's reading of Switch. No Switch trace or capture checks it.
- [inferred] Whether Switch's fade-in omits the voice master: Switch's refresh multiplies by it at `0x9a5d0`, and the fade-in play does not.
- [inferred] Pan and loop reuse at a group-tagged site have no corpus instance, so their Switch behaviour at such a site is not observed.
- [inferred] The Switch behaviour for an immediate SEPL on a pending action, from `0x6a448`, is not checked against a capture.
- [inferred] Rules 2 to 4 of the Switch scheduling rules come from static reading of the Switch code. No capture checks them.
- [inferred] Whether the Mahoyo Switch build applies the same scheduling and fade-in rules as Tsukihime Switch has not been checked.
