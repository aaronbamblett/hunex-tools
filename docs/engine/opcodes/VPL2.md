# VPL2

`_VPL2` plays a voice line at once, instead of handing it to the next message as `_VPLY` does. It takes the same stem as `_VPLY`. There is no stock Steam opcode for `_VPL2`. hunex-chs compiles this to `0x25f`, which stock `WoH.exe` does not implement, so the compiled script will not work in an unmodified game.

Source spelling: `_VPL2(B90_00_01_0000_0,03d00)`.

## Operands

| Position | Meaning | Allowed values and default |
|---|---|---|
| 0 | Voice stem | The voice file name. Its first three characters select the speaker group, as for `_VPLY`. [code] |
| 1 | Label or id | Unknown. The corpus always passes one, and its role is not settled, as for `_VPLY`. |

## Using it

- [knife] `_VPL2` plays at once. A voice is skipped when voices are off, or when its speaker's row is muted in Config.
- [code] `_VPL2` does not wait. Use `_VCWT` to wait for the voice to finish.
- [data] 16 uses in the corpus, 12 of them early: twelve in `scr0003`, and one each in `scr0315`, `scr0492`, `scr0494` and `scr0514`. Example: `dump/scr0003.txt:1`, statement 87, `_VPL2(B90_00_01_0000_0,03d00);`.

## Switch build

T addresses are offsets in the Switch module `main.bin`.

[code] `_VPL2` is an immediate variant of `_VPLY` on Switch. Both share the staging entry at T `0x773d0` and its name-derived pending and replay stores (`0x780f4` to `0x78120`). The dispatch tests for `_VPL2` at T `0x773b0` to `0x773bc` (`b.eq 0x773d0`), and for `_VPLY` at `0x773c0` to `0x773cc`. Both enter the same prologue at T `0x773d0`. The prologue returns at once if the execution byte at `0x1354e50` is nonzero. Otherwise it copies the stem operand (T `0x773e0`).

[code] After the pending and replay stores, the VPL2 test at T `0x7810c` takes the immediate branch at T `0x78128`. It copies the speaker state, clears the pending speaker, checks playback permissions and character configuration, and starts the voice (`0x781e4`). It clears the pending voice at `0x781f4` and continues dispatch. So a VPL2 line updates the persisted sound-id pair and heard bit in the same way as `_VPLY`. It does not wait for the clip to finish. `_VCWT` is a separate barrier.

[code] The immediate path applies the same group test as the message consumer. A muted group clears the request without starting a clip (T `0x7814c` to `0x78168`, branching to `0x781e8`). See `_VPLY` for the voice groups.

## Steam build

S addresses are virtual addresses in the stock Steam `WoH.exe`.

[code] No stock handler for `_VPL2` exists. The hunex-chs recipe lowers the same staging operands as `_VPLY` and then emits the custom zero-operand opcode `0x25f` (recipe `_VPL2:source`). A patched executable would need a handler for that opcode.

[data] The 250 Mahoyo CHS dumps from Steam contain no `0x25f` calls, while ordinary `_VPLY` occurs 9,082 times. This shows the opcode is absent from that corpus. It does not show that no native immediate voice facility exists.

## Differences

[code] On Switch, `_VPL2` plays at once. On Steam it has no stock form, so there is no equivalent to compare.

[inferred] A following message that replays the same cue, a muted cue that releases a waiting `_VCWT` too early, or a restore that keeps an obsolete request would each break Switch timing. The native ownership of the request reduces that risk, but does not prove it absent.

## Unverified

- [inferred] Onset timing against the clip, the staged volume and pan law, pending consumption, and skip and restore behaviour have not been checked against a Switch build.
- [inferred] A `_VCWT` after `_VPL2` should release after the clip's own length, and the next message must not replay the cue. Neither has been checked against a Switch build.
