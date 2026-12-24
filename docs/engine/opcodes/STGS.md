# STGS

STGS fades a picture slot's opacity over time. It sets a start opacity, an end opacity, a duration and an easing curve, and the slot fades between them. Scripts use it to fade a picture in or out. It has a stock Steam opcode, `0x245`, so an unmodified WoH.exe runs it. It does not wait by itself: a script that needs the fade to finish follows it with an `STCF` mask-8 wait.

Source spelling: `_STGS(0,0,0,0,0)`.

## Operands

| Position | Meaning | Unit or values | Default |
|---|---|---|---|
| 0 | Slot | 0 to 39 on Switch; 0 to 63 on WoH.exe [code] | 0 |
| 1 | Initial opacity | 0 to 255, upper-clamped on Switch [code] | Switch: the slot's saved opacity [code]. WoH.exe: a sentinel that the handler resolves from current state [code] |
| 2 | Target opacity | 0 to 255, upper-clamped on Switch [code] | Switch: 0 when absent or empty [code]. WoH.exe: a sentinel that the handler resolves from pending or current state [code] |
| 3 | Duration | milliseconds; Switch converts it to 60 Hz ticks as trunc(60 × n / 1000) [code] | 0 |
| 4 | Easing selector | 0 to 41, see [easing curves](../easing.md) | 0 |
| 5 | Not used | unread on Switch [code] | none |

## Using it

Example: `_STGS(3,0,255,500,0);` fades slot 3 from opacity 0 to 255 over 500 ms, linearly (selector 0).

Traps:

- [code] A blank target is not the same on both builds. Switch treats it as 0. WoH.exe resolves it from the pending or current value, so write the target explicitly on every call.
- [code] On WoH.exe a blank initial on a masked slot (after `_STTR(slot,26,1)`) collapses to a 0 to 0 tween, and the layer vanishes in one frame. Give an explicit initial opacity on masked slots.
- [code] On WoH.exe, clearing the mask after a masked fade (`_STTR(slot,0)`) shows the layer at full opacity.
- [code] On WoH.exe a non-positive duration can set the current alpha directly, with no fade.
- [code] Operand 5 is ignored on Switch.
- [inferred] After a save and load on WoH.exe, a blank-initial fade has no saved target to start from (see Save and restore).

## Switch build

[code] The call at T `0x79404` reaches the handler at T `0x63570`. The handler reads operands 0 to 4 with the defaults in the table. Slot 0 to 39 only: a larger slot does nothing (T `0x6361c` to `0x63620`). The initial opacity is read from the slot's saved halfword at context `+0x1e4` plus twice the slot, and is replaced when operand 1 is present (T `0x63630` to `0x63650`). Both initial and target are upper-clamped to 255 with a signed compare, so a negative value stays negative (T `0x63654` to `0x63680`). A missing target is 0 (T `0x636b4`).

[code] The duration is converted to ticks as trunc(60 × n / 1000) (T `0x636d4` to `0x636f0`). The handler divides initial and target by 255, saves the target as a halfword at `+0x1e4` plus twice the slot, and calls the tween creator at T `0x33ad0` and the selector setter at T `0x338d0` (T `0x63718` to `0x63748`). It marks the stage dirty, returns 0 and installs no wait (T `0x6374c` to `0x63758`). No audio call is on this path.

[code] The selector setter stores the selector at the slot's record `+0x88` and `+0x9a` (T `0x338d0`). The tween creator stores the target at `+0x24`, the delta at `+0xbc`, a counter at `+0x8a` and a step at `+0x8c` (T `0x33b20`, `0x33b2c`).

### Clock and easing

[code] For positive ticks the tween creator stores a 16-bit counter of 4096 and `step = trunc(-4096 / ticks)`. The per-frame walker (T `0x3de80` to `0x3dff8`) updates each counter and step pair as `counter = trunc(counter + step × delta60)`, where `delta60` is the frame delta in 60 Hz units, and clears both when the result is below 1.

[code] The draw-time evaluator (T `0x3d3b0` to `0x3d4b0`) computes `t = counter / 4096 - 1` while the counter is above 0, and calls the easing dispatcher at T `0x31d40` with the selector, `u = t`, base 1/4096, delta 1 and duration -1 (T `0x3d3c4` to `0x3d3ec`). The result `E` is the eased progress, and the alpha is `target / 255 + delta × (1 − E)` (T `0x3d3f0`). The counter starts at 4096 and falls to 0, so a fade with step `s` reaches zero after 4096 / |s| frames. [inferred] `delta` is the initial opacity minus the target, both divided by 255.

### Selectors

[code] The dispatcher at T `0x31d40` takes selector minus 2 as an index into a 40-entry halfword table at T `0x231ae2`, covering selectors 2 to 41. Selectors 0 and 1, and any value outside 2 to 41, take the linear branch (T `0x32498`). Here `t` is the progress from 0 at the start of the fade to 1 at its end (the dispatcher divides its input by the duration of -1). With `d` the delta and `b` the base, the decoded curves are:

- 0, 1 and other values: linear, `b + d·t` (T `0x32498`, `0x32f04`).
- 2: `b + d·t²` (T `0x31d80`).
- 3: `b + d·t(2 − t)` (T `0x31da0`, `0x31e08`).
- 6: `b + d·t³` (T `0x31e28`).
- 10: `b + d·t⁴` (T `0x31ef0`). The last step goes through a call to a power routine at T `0x14f9c0`, whose target is not named here.
- 35: back-out, `b + d·(1 + 1.70158·w² + 2.70158·w³)` with `w = t − 1` (T `0x322dc` to `0x32310`). The constants are `0x3fd9cd60` and `0x402ce6b0`.

[code] The other entries (4, 5, 7 to 9, 11 to 34 and 36 to 41) are the in, out, in-out and out-in forms of the usual curves. They are listed in [easing curves](../easing.md), and both builds draw them the same.

### RULE masks

[code] STGS does not name a RULE mask. Its handler does not call the RULE helper at T `0x4c400`, which has seven callers, none of them in STGS (T `0x59f24`, `0x5c204`, `0x5ecc4`, `0x60480`, `0x7a328`, `0x7c984`, `0x7fd98`). Neither does the tween creator or the selector setter.

### Mahoyo Switch

[code] The Witch build (Mahoyo's Switch version) dispatches `STGS` at W `0x5a204`, which branches to W `0x5ade4` and calls `0x443e0` at W `0x5ade8`.

[knife] In the Witch build, during a next-scene seek, skip mode or a TeaTime replay from the Archive, the stage keeps the target with zero frames in its fade words, where otherwise it keeps the start and the duration. The tween itself is created in both cases.

## Steam build

[code] Opcode `0x245`, handler at S `0x140102520`, registered at `0x1401067b9` to `0x1401067c7`. It takes five values from the argument stack. Slot 0 to 63 only: a larger slot exits (S `0x140102583` to `0x140102586`). The five-field recipe is `_STGS:0` (H `_STGS:0`).

[code] The recipe fills a missing or empty initial and a missing or empty target with the sentinel `0x80000000`. Duration and selector default to 0 (H `_STGS:0`). The handler resolves the sentinels from pending or current state, scales alpha, and sets the request at `+0x108`, the initial and target at `+0x110` and `+0x114`, the duration at `+0x118` and the selector at `+0x11c`. A non-positive duration can set the current alpha directly. It returns 0 (S `0x1401026a5`), and the sync applies opacity and mask state at S `0x140149fa9` to `0x14014a1e3`. STCF supplies the barrier.

[code] The pending target is written in native 16.16 units at `+0x114` (S `0x140102686`), not as the authored 0 to 255. The sync copies it to `+0x98` (S `0x14016ac57` to `0x14016ac5e`), then zeroes the whole pending request (S `0x14016acd9` to `0x14016acf2`). The per-frame record reset calls `0x1400d3b90` at `0x14016b2db` with `record+8`, which also resets `+0x98`. Masked fades hold node alpha at full opacity (S `0x14014b24b` to `0x14014b253`), so the last authored target cannot be read back from the node.

[code] The creation, reference-copy, full-copy and load writers do not keep the authored signed target through the per-frame reset. These are `0x1400d3f50` to `0x1400d3f5c`, `0x140100c20` (reference copy inherits `+0x98`), `0x140101024` (explicit create opacity overrides it), `0x1400d9510` (copies pending `+0x114`), and the load reader at `0x140167daf`, `0x140167db9` and `0x140167df0`.

[code] A masked fade with a blank initial collapses on WoH.exe. After `_STTR(slot,26,1)` the sentinel stays in the slot record at `+0x110`. The masked-tween sync (S `0x14014b1fd`, `0x14014b259`) substitutes the live opacity only when `+0x110` is -1. Otherwise the sentinel becomes start 0, so the tween runs 0 to 0 and the layer vanishes in one frame.

[code] The native install check refuses a masked fade that starts at full opacity. At S `0x14014a158` the start value is compared with `0x10000`, and a value at or above it (`jae` at `0x14014a15e`) skips the install.

[code] Clearing the pattern after a masked fade (`_STTR(slot,0)`) shows the layer at full opacity, because the masked fade runs with the node at full opacity (`+0x94` = `0x10000`).

### Timing

[code] WoH.exe's fade runs on a millisecond clock. The manager clock at S `0x140118350` reads `GetTickCount` or `timeGetTime` (IAT `0x1401f4180`, `0x1401f4778`), and S `0x14008d08f` stamps the result at manager `+0x1f0`. The node adds the manager's `+0x1f0` value minus the node's `+0xa0` value to its elapsed counter (S `0x1400912ca`). It computes `u = elapsed / duration` (S `0x1400913a0`, `0x1400913b5` to `0x1400913c9`), evaluates the easing dispatcher at S `0x140084d90` with the selector, and returns `delta × E`. The slot-alpha consumer (S `0x140149fa9` to `0x14014a1e3`) has no clock of its own.

[code] WoH.exe's selector cases are found through a byte table at S `0x140086008` and a rel32 case table at S `0x140085f60`. Selector 0 is linear (S `0x140085f19`), 2 is `u²` (S `0x140084dec`), 3 is `u(2 − u)` (S `0x140084e09`), 6 is `u³` (S `0x140084f56`), and 10 is `u⁴` (S `0x1400850e2`). Selector 35 is `1 + 1.70158w² + 2.70158w³` with `w = u − 1`, using constants at S `0x140285160` (1.70158) and S `0x1402852a8` (2.70158) (S `0x140085b57` to `0x140085f30`). The Switch and WoH.exe tables match for all of these selectors.

[code] STGS does not halve its timing. CLO4 does, because it writes easing `0x10001`, which evaluates `min(2 × elapsed / duration, 1)` (S `0x1400913f8` to `0x140091410`). STGS passes its authored selector through, and selector 0 goes to the linear branch.

### Save and restore

[code] Switch stores the target opacity for each slot as a halfword at `+0x1e4` plus twice the slot, and reads the same halfword as the default initial opacity (T `0x63630`, `0x63718`). [inferred] A blank-initial fade after a load therefore starts from the saved target. WoH.exe's native records do not keep the authored target (see Steam build), so a blank start after a load has no saved target to restore.

## Differences

[code] A missing target means 0 on Switch. On WoH.exe it means the retained pending or current value, because the sentinel is resolved from state. The upper clamp and storage widths also differ (T `0x636b4`, `0x63730`; S `0x140102639` to `0x140102686`). WoH.exe stores the duration as a dword. Switch quantises it to ticks and short counters.

[code] WoH.exe does not keep the authored signed target across the per-frame request reset. A blank start after a save and load therefore differs from Switch (see Save and restore).

[code] A later wait can remain pending on an unrelated or stale command record. This is the STCF barrier case (see `STCF`).

## Usage

[data] 8,110 calls in total, 1,584 of them in the early subset. Three calls have an empty target: `dump/scr0330.txt` statement 1886, and `dump/scr0376.txt` statements 1106 to 1107. No surveyed call omits operand 2 entirely.

[data] `FADS`, then `STGS`, then `STCF` occurs 2,823 times. `STRT`, then `STGS`, then `STCP` occurs 2,764 times.

[data] Example: `dump/scr0001.txt` statement 52, `_STGS(0,0,0,0,0);`, after `STRT` and before `STCP`.

[data] Mahoyo: 6,835 occurrences. `raw/1_0.chs@0x358` requests target 255 on slot 0 with retained initial alpha, then waits on mask 8 at `0x380`.

## Unverified

[inferred] Save mid-fade, load, and check the resumed start opacity against Switch's saved target (T `0x63630`; S `0x140102520`). WoH.exe's native records keep no authored target across a load.

[inferred] The wait after an interrupted fade is not directly observed on either build. Settling it needs a fade interrupted by an STGS with an omitted target, followed by a mask-8 STCF, with alpha and completion recorded on both builds (T `0x33ad0`; S `0x140102520`).

[inferred] Negative alpha is not proven. Switch clamps only upward, and the WoH.exe handling of negative values has not been checked.

[inferred] The frame-delta and frame-skip behaviour of the Switch clock is not captured. It should be captured before the clock or evaluator is relied on.
