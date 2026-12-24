# VCWT

`_VCWT` waits until the voice channel is idle, so the script resumes when the current voice line has finished. It takes no operands and shows nothing itself. There is no stock Steam opcode for `_VCWT`. hunex-chs compiles this to `0x260`, which stock `WoH.exe` does not implement, so the compiled script will not work in an unmodified game.

Source spelling: `_VCWT()`.

## Using it

- [code] `_VCWT` holds the script while the voice channel is busy. It does not hold for elapsed script time.
- [knife] The script sees a sound as stopped three frames after its last sample. So `_VCWT` followed by `_SEPL` starts the effect about 55 to 75 ms after the voice ends.
- [code] A voice whose group is muted is not played, and `_VCWT` does not wait for it, because no channel becomes busy.
- [data] 75 uses in the corpus, 18 of them early, all operandless, across 38 scripts. Example: `dump/scr0003.txt:1`, statement 91, `_VCWT();`. `_VPL2` and animation setup precede it, and another sprite or animation follows.

## Switch build

T addresses are offsets in the Switch module `main.bin`.

[code] Dispatch at T `0x770b0` calls `0x99c20`, which reads the voice channel state through `0x98d40(-1)` and reads its first dword. A zero result continues at `0x76730`. A nonzero result branches to the yield handling at `0x7c79c`. The release condition is therefore a channel that is idle, not elapsed script time. The command changes the timing of the script but starts no sound.

## Steam build

S addresses are virtual addresses in the stock Steam `WoH.exe`.

[code] There is no stock handler for the custom zero-operand opcode `0x260`, so a Steam script that uses `_VCWT` needs a patched executable. Stock `WoH.exe` does not register `0x260`.

[data] The 250 stock Mahoyo CHS dumps contain no `0x260` calls.

## Differences

[code] On Switch the barrier waits for the channel to go idle. On Steam there is no stock barrier, so a script cannot rely on one.

[inferred] A channel that never becomes idle, or a dependency that never completes, could hold a barrier indefinitely in a patched Steam build. Cancellation and replacement at runtime have not been checked.

## Unverified

- [inferred] The behaviour of a Steam barrier when a request is cancelled, replaced or skipped has not been checked against a Switch build.
- [inferred] A barrier on a voice whose group is muted has not been checked on Steam.
