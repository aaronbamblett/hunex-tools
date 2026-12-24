# RTMN

`_RTMN` ends the scene like `_RTM_`, but keeps the background music playing across the return. It takes no operands. The stock Steam build has no RTMN opcode, so a Steam script that uses it needs a patched executable.

Source spelling: `_RTMN()`.

## Using it

- [code] `_RTMN` does not start a track or wait for music. It only changes the return and cleanup, so the current music carries on.
- [knife] `_RTMN` ends the scene but keeps the BGM playing.
- [inferred] Music is kept only if a track is playing when the return happens. A return with no track has nothing to keep.
- [data] 1 use in the corpus, and it is early. Example: `dump/scr0002.txt:1`, statement 127, `_RTMN();`. It follows `_RDED(485)` and precedes `_END_`.
- [data] The corpus's only `_RTMN` is in `dump/scr0002.txt`, which has no music commands, so its keep-music return has no track to keep.

## Switch build

T addresses are offsets in the Switch module `main.bin`.

[code] Operandless keep-music return. T `0x76fe4` to `0x76fec` stores a nonzero byte at `0x1354e6d`, then branches into `_RTM_`'s return checks and return path (`0x77d30`, `0x7c774`, `0x7c870`). The teardown consumes that byte and skips the music stop `0x99e70` (`0x5ebbc`).

[code] The command changes the return and control state, and the cleanup policy. It does not start a track or wait for music to finish.

## Steam build

[inferred] The stock Steam build has no RTMN handler. The keep-music return needs a patched executable on Steam. The stock teardown resets both music banks, so a stock return does not keep the track (see `_RTM_` and `_RTM2`).

## Differences

[code] Switch consumes the keep-music byte in its teardown. Steam's stock teardown has no such byte, so the keep-music return needs a patched executable there.

## Unverified

- [inferred] Keep-music continuity on Steam, including fade timing and save and load during the flag, has not been checked.
