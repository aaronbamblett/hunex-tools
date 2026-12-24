# SESP

`_SESP` stops sound effect (SE) channels at once. A channel number of -1 stops all 20 channels. The stock Steam opcode is `0x194`.

Source spelling: `_SESP(-1,)`.

## Operands

| Position | Meaning | Allowed values and default |
|---|---|---|
| 0 | Channel | Signed. Switch reduces it modulo 20. A negative value stops all channels 0 to 19. Steam takes a 32-bit value: a negative value stops records 0 to 19, and a positive value at or above the channel record count does nothing. [code] |
| 1 | Control | Present in 14 corpus calls, as an empty field. [data] [inferred] Neither build's stop is shown to depend on it. On Steam the handler pops this and one further value after the channel (see Steam build). |

## Using it

- [code] `_SESP` stops the channel at once, without a fade.
- [knife] With a negative channel it clears every channel's loop words and drops its queued SE command unrun. Outside a next-scene seek, it stops the channel at once.
- [code] Neither build waits. The script continues at once.
- [data] 18 uses in the corpus, none early. Fourteen calls have a trailing empty field, and four give a single channel. Example: `dump/scr0140.txt:1`, statement 5626, `_SESP(-1,);`.

## Switch build

T addresses are offsets in the Switch module `main.bin`.

[code] Dispatch at T `0x7921c` to `0x79228` selects the inline handler at T `0x79874`. It reads operand 0, narrows it to signed 16 bits, and reduces it modulo 20. A negative channel expands to all channels 0 to 19 (`0x79880` to `0x798c8`). For each selected channel it calls the stop at `0x9a7a0` unless the engine gate suppresses it. It then clears the ids through `[0x351a10]`, and the remembered and queued SE records at base `0x1354e58`, before it continues dispatch (`0x79928` to `0x79944`).

## Steam build

S addresses are virtual addresses in the stock Steam `WoH.exe`.

[code] Opcode `0x194`, handler at S `0x140107ab0`. It pops three values: the channel, a fade duration stored at record `+0x78`, and a delay stored at `+0x7c`. These are the fields [SEFD](SEFD.md) uses. The `_SESP:0` recipe in hunex-chs pushes 0 for both, so the stop is immediate.

[code] A negative channel loops over records 0 to 19 (S `0x140107af5` to `0x140107f17`). The loop runs twice, with ten unrolled records per pass. Each record is written only if its index is below the channel record count. The count is the record array size (from `+0x330` and `+0x338` of the state block reached through the VM (the script interpreter)'s `+0x2508` pointer) divided by 0xa8.

[code] A non-negative channel is bounded against the same count. A value at or above the count does nothing. Otherwise the one record at the channel's position is written (S `0x140107f36` to `0x140107f97`).

[code] Each written record gets the flag at `+0x00` set to 1, the flags at `+0x70` and `+0x74` set to 1, the duration at `+0x78` and the delay at `+0x7c`. The handler returns 0 on every path (S `0x140107f1d` to `0x140107f35`, `0x140107f9a` to `0x140107fa3`), so SESP never waits.

[data] The stock Mahoyo CHS dumps contain 140 calls to `0x194`. `raw/1dot5_1.chs@0xc7b0` follows a music-stop opcode and uses channel 0 with both controls 0.

## Differences

[code] Switch clears queued state as well as stopping (T `0x79928` to `0x79944`). Steam writes stop flags into each selected record (`+0x70` and `+0x74`) and clears no queued state in the handler.

[code] Switch wraps positive out-of-range channels modulo 20. Steam does nothing for a channel at or above the record count.

[inferred] A delayed start could race a pending stop differently on the two builds. Do not replace `_SESP` with an SE command that has a delay on the assumption that the timing matches.

## Unverified

- [inferred] Whether a queued delayed start is cancelled by an all-channel stop on Steam, and how quickly a pending stop takes effect, has not been checked. The handler sets the stop flags, but what the SE updater does with them is not traced. No corpus site stops a channel that has a queued start. The check would schedule a delayed looping SE on two channels, issue an all-channel stop, and wait past the scheduled onset on both builds.
