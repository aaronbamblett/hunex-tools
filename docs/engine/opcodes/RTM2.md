# RTM2

`_RTM2` arms the keep-music flag, so the next scene teardown leaves the background music playing. It does not end the scene. The script carries on to the next statement. The stock Steam build has no RTM2 opcode, so a Steam script that uses it needs a patched executable.

Source spelling: `_RTM2()`.

## Using it

- [knife] `_RTM2` only sets the keep-music flag.
- [code] `_RTM2` does not return. The script continues to its next statement, which must still run. In the corpus, the next statement is a completion mark.
- [code] The flag is consumed by the next teardown, which is the return from the scene (see `_RTM_`). A teardown that never runs leaves the flag set.
- [data] 1 use in the corpus, and it is early. Example: `dump/scr0003.txt:1`, statement 2126, `_RTM2();`. It follows a 2,500 ms `_WTTM` and precedes `_RDED` and then `_RTM_`.

## Switch build

T addresses are offsets in the Switch module `main.bin`.

[code] Operandless arm of keep-music without a return. T `0x78ac4` to `0x78acc` writes a nonzero byte to `0x1354e6d`, and continues at ordinary dispatch `0x76730`. It does not run `_RTM_`'s return checks and does not yield. The next teardown consumes the flag at `0x5ebbc`, and that skips the music stop `0x99e70`.

## Steam build

[inferred] The stock Steam build has no RTM2 handler. Ordinary scene returns use `0xf4` (`raw/1_0.chs@0x7d80`). The stock teardown resets both music banks, so the flag has no effect without a patch.

## Differences

[code] Switch's flag is a byte in its own state. On Steam, the music reset that keeps the native mode 1 track is reached only through the save job (see `_RTM_`).

[inferred] Treating `_RTM2` as a return would skip the completion mark that follows it in `dump/scr0003.txt`. Treating it as a no-op would lose the music.

## Mahoyo Switch

- [knife] Knife reports that its Witch on the Holy Night build does not implement `_RTM2`.
- [inferred] A search of the Mahoyo Switch code finds dispatch compares for `_RTMN` (W `0x502f4`) and `_RTM_`, but none for `_RTM2`. The search was not exhaustive.

## Unverified

- [inferred] Whether the keep-music byte at `0x1354e6d` survives save and load on Switch has not been checked.
- [inferred] Save and load with the flag set, on Steam, has not been checked.
