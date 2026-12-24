# MFAD

`_MFAD` fades out the current background music (BGM) over a duration, or stops it at once when the duration is zero. A script uses it to end a track before the next one starts. The stock Steam opcode is `0x185`. Its wait form, tag 011 nonzero, works in stock Steam as well.

Source spelling: `_MFAD(,,`001:4000,,`011:0)`.

## Operands

| Position | Meaning | Allowed values and default |
|---|---|---|
| Tag 001 | Fade duration | Milliseconds. Switch reads it as signed 16-bit, and Steam stores it as a dword. Zero or negative stops at once on Switch. [code] |
| Tag 011 | Wait control | 0 returns at once with no wait. Nonzero, or missing on Switch, makes the handler wait. [code] |
| Unused | Third field | Steam discards it. [code] |

## Using it

- [code] With tag 011 set to 0, the script continues at once while the fade runs.
- [code] A duration of 0 stops the track at once on Switch.
- [code] A missing or nonzero wait control on Switch counts down about duration/16 and makes the handler return 1, a timed script yield. It is not a wait for the clip to end.
- [code] On Switch the stream stops once the level reaches 0. On Steam the track is silent at the end of the fade and its stream stays open.
- [code] After a fade, the track is silent. A later `_MVOL` on that channel is dropped (see MVOL).
- [data] 724 uses in the corpus, 135 of them early. All 724 specify a wait of 0. A duration-0 stop occurs only in a debug menu.

## Switch build

T addresses are offsets in the Switch module `main.bin`.

[code] Handler T `0x64da0` reads tag 001 as a signed 16-bit duration, and tag 011 as the wait control (`0x6503c` to `0x650cc`, `0x65134` to `0x65148`).

[code] A positive duration computes the fade rate `remembered * 1000/60 / duration`, in units per frame, toward zero. It starts from the live level (`0x650f8` to `0x65124`) and calls `0x9a1d0`. It replaces any MVOL rate still active, so the ramp runs from the live level at the start of the fade. The audio state at `0x98cf0(-1)` is set to fade or stop mode by `0x9a1d0`. The stream stops once the level is 0 or less (`0x99620` to `0x99640`).

[code] A nonpositive duration stops the music through `0x99e30`. The remembered track is set to -1 at `0x65130` and `0x65194`.

[code] An explicit tag 011 of 0 returns 0 without yielding (`0x65138` to `0x65184`). A missing or nonzero wait control writes a countdown of about duration/16 through `[0x351508]`, and returns 1 (`0x6514c` to `0x65174`). The dispatcher branches on that return at `0x78404`.

### Mahoyo Switch

[code] The Switch build of Witch on the Holy Night dispatches the same code at W `0x58154`, which branches to the handler at W `0x58868`. The notes trace the dispatch only. [inferred] The handler body is not traced.

## Steam build

S addresses are virtual addresses in the stock Steam `WoH.exe`.

[code] Opcode `0x185`, handler at S `0x1401072e0`. The hunex-chs recipe `_MFAD:0` pushes `(wait, duration, unused 0)`. The handler discards the top field, reads the duration and the wait, and selects the current BGM channel from the global `0x1405aaf28`. It marks the pending music record `+0`, `+0x70` and `+0x74`, stores the duration at `+0x78`, and returns 0 when the wait is 0 (`0x140107308` to `0x14010739a`, `0x1401074a4`).

[code] A nonzero wait constructs a task (vtable `0x140283d00`, channel = current, kind 1, mask 2) and yields through `[ctx+0x24e8]` (`0x14010740a` to `0x1401074c7`). The task polls the status of a tracked audio request through S `0x140123b10`, not playback directly. Skip, direct mode and cancellation can release it (`0x14013e330` to `0x14013e4c1`).

[code] The fade stamps its start and end ticks and moves the multiplier to 0 linearly, so the track is silent at the end. The stream stays open. The fade does not stop it.

[code] An MFAD marks the channel's record, and the merge that follows clears its name. A later MVOL on that channel is dropped from the start of the fade, not from its end (see MVOL, Steam build).

[data] Mahoyo has 328 calls. `raw/1_0.chs@0x66d0` uses wait 0, duration 10000 and unused 0.

## Differences

[code] Switch's wait counts down script time. Steam's task checks the audio request (T `0x6514c` to `0x65174`; S `0x14013e3cf`).

[code] Switch narrows the duration to signed 16 bits (`0x650b8`). Steam stores a dword (`0x140107394`).

[code] Switch's stream stops at zero. Steam's fade silences the track and keeps the stream open. [inferred] The audible result is the same: the track stays silent, a later MVOL is dropped, and a later MPLY of the same track restarts it from the beginning. This last step has not been traced on Steam.

## Unverified

- [inferred] A wait-enabled MFAD (tag 011 nonzero) does not occur in the corpus. Its equivalence on Steam is not checked.
- [inferred] A fade interrupted by an MVOL, another MFAD or an MPLY, and save or load during a fade, are not compared with a Switch build.
- [inferred] The Steam task's completion when the underlying request never finishes. No deadline is established.
