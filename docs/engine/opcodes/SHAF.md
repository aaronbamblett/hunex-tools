# SHAF

SHAF stops the whole-stage shake that `SHOK` starts. With no operand the shake ends at once, with no fade and no wait. SHAF has a stock Steam opcode, `0x341`, so an unmodified WoH.exe runs it. Scripts use it when the screen should settle after a shock.

Source spelling: `_SHAF()`.

## Operands

One optional operand on Switch, read as a signed 16-bit value [code]. Omitted, or 0, the shake stops at once [code]. The operand form is not used by any script in the corpus [data], and WoH.exe accepts no operand (see Steam build).

## Using it

Example: `_SHAF();` ends the shake that an earlier `_SHOK` started, at once.

Traps:

- [code] Without an operand the stop is immediate. The shake does not fade out.
- [code] On Switch, a fade time that gives a frame total of zero or less stops the shake at once.
- [code] On WoH.exe the recipe `_SHAF:0` takes no operands (arity 0), so `_SHAF(300)` has no recipe there and is not a valid call.
- [code] A delayed `SHOK` that has not started yet survives `SHAF` and still starts later.
- [code] SHAF does not touch the per-slot quake banks on either build.

## Switch build

[code] Dispatch at T `0x79740` calls the handler at T `0x600d0`. The handler tests the first character of the operand (T `0x60100` to `0x60108`). If the operand is empty, the next character being `)`, `,` or `;`, it calls the stop helper at T `0x2f760` with zeros. Otherwise it evaluates the operand, sign-extends it to 16 bits and calls T `0x2fbf0`. Both paths clear the save tag (see Save and restore) and return zero.

[code] The stop helper clears the global shake record at T `0x9e52a8`: the active flag, both outputs and the latch at +0x80. It sets the mode at +0x6c to -1 and the frame total at +0x84 to zero, so the shake stops at once. It also sets a global at T `0x462b14` to -1.

[code] With a value, `0x2fbf0` reads the latch at +0x80. The only writer of a value into the latch is the helper at T `0x2f9a0`, called only from T `0x60050` with 0, and the stop helper also clears it (T `0x2f788`). So the latch is 0 on every path that reaches this code. The handler then sets the frame total to trunc(3 × value / 50) (T `0x2fc3c` to `0x2fc68`). If the total is above zero, it sets the values at +0x98 and +0x9c to minus the amplitudes at +0x90 and +0x94, each divided by the total, and leaves the mode and the active flag as they are (T `0x2fc14` to `0x2fc34`). If the total is zero or less, it takes the stop path (T `0x2fc6c`).

[code] The operand form does not fade out. The next mode-1 update clamps the decay at +0x9c to a floor of 0 (T `0x30454`), and that decay is now negative. So while mode 1 is still active the output is zero from that update on, and the total counts down with no output (T `0x303e0` to `0x304f8`).

[code] Neither path touches the delayed `SHOK` request, the second quake record or the per-slot banks. The next frame update clears the `SHOK` outputs once the total is zero (T `0x303e0` to `0x304d0`).

### Save and restore

[code] The state copy at T `0x5ccf8` reads a tag at context +0x19ae. Tag 1 restores the shake from the saved values at +0x19b0 to +0x19b4 through the record-setting helper at T `0x2f760`, with -1 as its third argument (T `0x5cd0c` to `0x5cd1c`). Tag 2 restores the smooth shake from +0x19b0 to +0x19b6 (T `0x5cd24` to `0x5cd60`). Tag 0 restores nothing.

[code] `SHAF` writes tag 0 on both paths, so a save taken after `SHAF` restores no shake. The only nonzero tag write is tag 2, made by the handler at T `0x5fb20` (T `0x600a8`), which belongs to a command whose name ends in `KAH`. No script uses it. `SHOK` never writes a tag.

### Mahoyo Switch

[code] The Witch build (Mahoyo's Switch version) dispatches `SHAF` at W `0x5850c`, which branches to W `0x5a94c`, and that block calls `0x10840` at W `0x5a98c`.

## Steam build

[code] Opcode `0x341`, handler at S `0x1401055a0`. It pops the one operand and discards it without reading it. It then sets the request flags at +0x70, +0x74, +0xa8 and +0xac to 1 and returns zero, so the script does not wait. The compiler recipe `_SHAF:0` (H `_SHAF:0`) pushes a dummy 0 and calls `0x341`, so `_SHAF()` always reaches the handler with one value to discard.

[data] 193 static occurrences of opcode `0x341` in the 250 Mahoyo script dumps (`raw/*.chs`). These are static counts, not reachability.

## Differences

[code] Switch clears the shake record at once. WoH.exe sets request flags for its shake update to read later. [inferred] The frame that reads those flags is not traced, so WoH.exe may keep the previous offset for one more frame.

[knife] The knife engine writeup's shake module fades a shake out over 60 × ms / 1000 frames, and a zero value stops it at once. The frame count matches the Switch code above, but our reading is that the picture stops moving at once and only the counter runs on.

## Usage

[data] 397 calls in the Tsukihime script dumps, all `_SHAF()` with no operand. 96 of them are in scr0001 to scr0123. Example: scr0001, statement 12, `_SHAF();`. These are static occurrences, not execution counts.

## Unverified

[inferred] Whether the operand form shows a visible fade on Switch: the code and knife disagree (see Differences), and no script uses it.

[inferred] The reader of the global at T `0x462b14` has not been traced.

[inferred] The WoH.exe update that reads the request flags after `0x341` has not been read, so the frame on which the picture settles is open.

[inferred] No corpus site runs `SHAF` while a shake is still moving under normal reading waits, so a stop in the middle of a shake has no corpus case.
