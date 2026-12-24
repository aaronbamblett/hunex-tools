# RTM_

`_RTM_` ends the current scene and returns control to the game's menus, such as the title screen. A script uses it at the end of a scene, after its last jump. On Switch the scene fades out and the title screen follows. The stock Steam opcode is `0xf4`.

Source spelling: `_RTM_()`.

## Using it

- [code] `_RTM_` is not a timed wait. The scene's visible and audible end comes from the teardown it triggers.
- [code] Music is stopped by the teardown, unless the keep-music flag is set (see `_RTMN` and `_RTM2`).
- [knife] The teardown also stops every SE channel and the voice.
- [data] 545 uses in the corpus, 123 of them early. Example: `dump/scr0001.txt:1`, statement 8434, `_RTM_();`. It follows the scene's jump and precedes `_END_`.

## Switch build

T addresses are offsets in the Switch module `main.bin`.

[code] Operandless scene return at T `0x77d30`. If the execution byte at `0x1354e50` is nonzero, the command yields. If the mode halfword (pointer at T `0x351a28`) is nonzero, the command continues without returning (`0x77d30` to `0x77d4c`). On the normal path the handler calls `0x5db90` if its active-state halfword is set, clears that halfword and the field at `+0x19a4` of a second state block, and calls teardown `0x5eb20`. It then sets execution state 2 at `0x1354e8c` and yields (`0x7c774` to `0x7c798`, `0x7c870` to `0x7c880`).

[code] The teardown handles music, and consumes the keep-music byte at `0x1354e6d` (`0x5ebbc`). When that byte is set, it clears it and skips the music stop at `0x99e70`. The return is lifecycle control, not a timed wait. Visible and audible effects come through the cleanup.

## Steam build

S addresses are virtual addresses in the Steam `WoH.exe`.

[code] Opcode `0xf4` is registered at S `0x14007a7e0` to `0x14007ddd0`. The handler returns scheduler status 3. The dispatcher then removes and destroys the VM (`0x14007e91a` to `0x14007e9c0`). The destructor releases its storage (`0x14007aab0`). The outer scene teardown at `0x1400e6b30` calls the reset at `0x1400d78f0`. No script operands or flags are popped.

[code] The music reset at S `0x1400d7a40` keeps native mode 1 and stops other modes, with stop bits and a duration of 50 (S `0x1400d8bfc` to `0x1400d8ccd`). The teardown reaches it only through the save job at S `0x1400e3e40`. The reset at `0x1400d78f0` tears down transitions only. The teardown can also stop all music and sound effects through S `0x1400d9bf0`, reached at S `0x1400e6c5c` and gated by `0x1405aae8c`. The handler itself does not stop music.

[data] Mahoyo uses `0xf4` 333 times across 250 raw files. `raw/1_0.chs@0x7d80` follows its scene transfer and precedes `END_`.

## Differences

[code] Switch sets the scene execution state and calls its teardown inside the handler. Steam returns scheduler status to the dispatcher, and tears down through the outer scene code. The music cleanup policy differs between the two.

[code] Stock Steam teardown resets both music banks, so a keep-music flag has no stock Steam effect (see `_RTM2`).

## Unverified

- [inferred] The keep-music path on both builds has not been checked with active music, control state, and a following return.
