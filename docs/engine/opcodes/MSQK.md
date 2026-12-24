# MSQK

MSQK shakes the message window for a short time: the message backdrop and the text move together, then settle. It does not move the stage sprites. Scripts use it for a bump when a speech bubble or a message appears. Tsukihime's Switch version uses this command. Stock WoH.exe has no MSQK opcode, so a script that uses MSQK needs a patched executable. The nearest native command is SHOK (opcode `0x340`), which shakes the whole stage and is not the same effect [inferred].

Source spelling: `_MSQK(500,5,1)`.

## Operands

| Position | Meaning | Unit or values | Default |
|---|---|---|---|
| 0 | Duration | milliseconds, unsigned 0 to 10000; outside that range resets to 1000 | 1000 |
| 1 | X amplitude | pixels on a 1280×720 screen, so 5 moves at most 7.5 px at 1080p; each sample is uniform in plus or minus the amplitude [code] | 5 |
| 2 | Y amplitude | as operand 1 [code] | 5 |

## Using it

Example: `_MSQK(500,5,1);` shakes the message window for 500 ms, with X amplitude 5 and Y amplitude 1.

Traps:

- [code] MSQK moves the message backdrop and the text only. Stage sprites do not move. Use SHOK or the slot quake commands for those.
- [code] A duration outside 0 to 10000 resets to 1000 ms.
- [code] On Switch the backdrop moves only in page mode (F822 nonzero) with F1104 at zero. In the other window layouts only the text moves (see Differences).
- [code] The call does not wait and plays no audio.

## Switch build

[code] Dispatch at T `0x76edc` calls `0x3a3a0(duration,arg2,arg1)`. The global state at T `0x9e5288` holds the duration, elapsed milliseconds, the scaled amplitudes and the output. The update at T `0x3db40–0x3dbbc` samples the displacement until expiry, then zeroes it. The update adds `frames × min(cfg,2) × 1000/60` to elapsed (T `0x3db30–0x3db80`), so elapsed follows rendered time. Each sample is uniform in `[−amp, amp]` (T `0x3db8c–0x3dba0`, T `0xa7850`).

[code] The message renderer (T `0x3a430`) consumes the output. Backdrop additions are at T `0x3a9ec–0x3aa40` and `0x3aab0–0x3ab00`, and text additions at T `0x3b538–0x3b550` and `0x3bf98–0x3bfe8`. Stage sprites and separate marker draws do not use the output. The handler starts the shake without waiting and makes no audio request.

[code] Switch clears MSQK at the engine reset (T `0x3dad4–0x3daf8`).

[code] The offset is applied in the 640×448 message space: the setter scales the X amplitude by 640/1280 and the Y amplitude by 448/720, and replaces a duration above 10000 with 1000 (T `0x3a3a0–0x3a400`). The comparison is unsigned, so a negative duration also becomes 1000.

### Mahoyo Switch

[code] The Mahoyo Switch build has no MSQK dispatch, and its scripts never use the command [data].

## Steam build

[code] Stock WoH.exe has no MSQK opcode. The nearest native command is SHOK, opcode `0x340` (S `0x1401054e0`), which shakes the stage. It is not the same effect.

## Differences

[code] The Switch renderer picks a window layout from F822 and F1104, and only the page-mode layout adds the shake to the backdrop (T `0x3a91c–0x3a92c`, `0x3a9ec`, `0x3aab0`). Its text shake is gated by a halfword at T `0x17fe3f0`. That halfword is set only during the touch backward-scroll (T `0x41ea0`, `0x42984`). WoH.exe has no equivalent of that control, so the text gate has no direct WoH.exe mapping [inferred].

## Usage

[data] 30 calls in all, none in scr0001 to scr0123, out of 549 `dump/scr*.txt` files. These are static occurrences, not execution counts.

[data] Example: `dump/scr0496.txt` statement 1363, `_MSQK(500,5,1);`. Nearby commands are WKST, WKST, MSQK, VPLY and WKAD.

[data] On a Switch capture of `dump/scr0496.txt` (with F822 set), the bubble rim and the text shake together for about 333 ms, with peak offsets of about 7.5 px in x and 1.4 px in y. Both settle about 10 frames after the bubble appears.

## Unverified

[inferred] The part of the lifetime before the bubble is visible cannot be seen in pixels and is not verified.

[inferred] How often F822 is zero during ordinary story play has not been measured. Scripts set it themselves with WKST, and [knife] describes it as page mode, switched on by the start script.

[inferred] The separate marker shake and the voice that follows the bubble have not been compared.

[knife] knife moves the whole message layer in every layout. The Switch code above moves the backdrop only in page mode. The two have not been compared on screen in another layout.
