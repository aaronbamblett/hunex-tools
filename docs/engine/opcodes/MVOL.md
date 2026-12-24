# MVOL

`_MVOL` ramps the volume of the current background music (BGM) to a target over a duration. The music keeps playing while it ramps, and the script does not wait for the ramp. A script uses it to fade music up or down, often after an `_MFAD`. The stock Steam opcode is `0x186`.

Source spelling: `_MVOL(,,`001:5000,,`017:80)`.

## Operands

| Position | Meaning | Allowed values and default |
|---|---|---|
| Tag 001 | Ramp duration | Milliseconds. Switch reads it as signed 16-bit and divides by at least 1. Steam stores a dword and clamps values of 0 or less to 1. [code] |
| Tag 017 | Target volume | 0 to 100. Steam clamps to that range in its native core. [code] |
| Unused | Third field | Steam discards it. [code] |

## Using it

- [code] `_MVOL(,,`001:5000,,`017:80)` ramps the current BGM to volume 80 over 5000 ms, from its current level.
- [code] `_MVOL(,,`001:3000,,`017:0)` ramps the BGM to silence over 3000 ms.
- [code] Neither build waits for the ramp. The script continues at once. Use a wait command to hold the script until the ramp ends.
- [code] On Switch, a ramp only changes the volume while the music channel is active. On Steam, an MVOL with no active track is dropped.
- [code] On Steam, an MVOL is dropped from the moment an `_MFAD` starts on that channel, not when that fade reaches 0.
- [data] 780 uses in the corpus, 142 of them early. All carry tags 001 and 017.

## Switch build

T addresses are offsets in the Switch module `main.bin`.

[code] Handler T `0x651a0` searches the tags at `0x65444` to `0x654d8`, and narrows both to signed 16 bits. It reads the remembered volume at `0x1354e70`. It computes the rate `|target - remembered| * 1000/60 / max(duration, 1)` per frame (`0x65518` to `0x65550`), calls `0x9a220`, then writes `remembered = target` unconditionally at `0x65554`.

[code] The sound helper updates the target and rate only when the current music channel state is active (`0x9a220` to `0x9a258`). The handler returns 0 at `0x65560`. The change is asynchronous, with no voice or music completion wait.

[code] The BGM percent is read from the global at T `0x141d6b0` and passed to the audio call at `0xeba48`. The call uses it as an index into a table of per-percent records, whose pointer is at the audio object's `+0x18` and whose count is at `+0x20` (T `0xeba98` to `0xebab8`). Those records are built at run time, so the percent-to-gain curve is not in `main.bin` (see Unverified). The BGM master is then applied as a signed byte times 0.01 (T `0x99d88` to `0x99da8`). A 0 to 128 slider word becomes a percent by `floor(raw*100/128)`, clamped to 0..100 (T `0xabaa0`: multiply by 100, shift right by 7, clamp).

### Mahoyo Switch

[code] The Switch build of Witch on the Holy Night dispatches the same code at W `0x57a60`, which calls the handler at W `0x45e80`. The notes trace the dispatch and the handler entry only. [inferred] The volume and duration reads are not traced in the Witch build.

## Steam build

S addresses are virtual addresses in the stock Steam `WoH.exe`.

[code] Opcode `0x186`, handler at S `0x1401074e0`. The hunex-chs recipe `_MVOL:0` emits `(target, duration, unused 0)`. The handler discards the top field, clamps a duration of 0 or less to 1, and selects the current BGM channel through `0x1405aaf28`. It marks that channel's pending record: active at `+0`, gain flag at `+0x80`, sentinel `-1` at `+0x84`, target at `+0x88` and duration at `+0x8c`. It returns 0 without creating a task (`0x1401074f4` to `0x1401075a5`). Native state merging copies the target into the current and active music state (`0x14016b7ae` to `0x14016b7df`).

[code] The per-frame consumer treats a pending MVOL as droppable when the channel has no state or an empty name. Then no request is made (`0x14014bc46` to `0x14014bc5f`, empty test `0x1400170b0`).

[code] The native ramp core is at `0x14017a510`. It clamps the target to 0..100 (`0x14017a52f` to `0x14017a53d`). It stores the start tick from `GetTickCount64` at `+0x28` and the end tick (start plus duration) at `+0x30`. It copies the gain at the call into `+0x38`, the target into `+0x3c`, and sets `+0x20` to 1 (`0x14017a540` to `0x14017a58e`).

[code] The stepper at `0x14017d300` is linear in wall-clock milliseconds, not per frame. Gain is `trunc(start + (target - start) * (now - start) / (end - start))` (`0x14017d320` to `0x14017d37b`), truncated rather than rounded. A timer with a 20 ms interval drives it (callback `0x14017d440`, registered at `0x14017bdbf`).

[code] After an `_MFAD`, or an `_MPLY` that replaces the track, the merge at S `0x14016b82e` to `0x14016b8bb` clears the name and replaces the channel's state with a fresh record. A later MVOL on that channel is dropped from the start of the fade, not from its end. [inferred] This matches Switch's active-record gate (`cbz` at T `0x9a238`).

[data] Mahoyo has 213 calls. `raw/1_0.chs@0x5270` uses target 0, duration 100 and unused 0, and follows an SE start.

## Differences

[code] Switch uses signed 16-bit operands and a rate based on the remembered target's delta. Steam stores the target and duration as dwords in a pending command, and clamps the duration to at least 1 (T `0x65490`, `0x654cc`, `0x65514`; S `0x14010751e` to `0x14010759e`).

[code] Switch writes `remembered = target` even with no active record (T `0x65554`). Steam leaves its remembered value stale in the dropped cases.

[inferred] No audible effect of that difference was found. Interrupted ramps, negative or out-of-range targets, and an MVOL with no active music may still differ.

[code] Neither build waits for the ramp to reach its target (T `0x65560`; S `0x1401075a5`).

## Unverified

- [inferred] Whether a zero delta freezes the ramp on Switch. The rate formula gives zero, but the freeze has not been observed.
- [inferred] Interrupted ramps on both builds: the envelope, remembered target and continuation timing.
- [inferred] An MPLY followed at once by an MVOL, an MVOL with no active music, a stop and restart, and save and load are not checked against a Switch build.
- [inferred] The BGM curve from percent to gain is open. Knife reads it as a quadratic ease followed by a 100-point table. The Switch code passes the percent to a table of per-percent records that is built at run time, so the table's values are not read here. Neither reading has been checked against the other.
- [code] Rate arithmetic on Steam uses integer millisecond rounding, which differs from the Switch per-frame rate by less than one 60 Hz frame.
