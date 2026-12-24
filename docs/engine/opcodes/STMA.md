# STMA

Starts an authored keyframe animation on a sprite slot. The slot then moves, scales, fades, switches variant images or changes blend mode as its keys say, while the script carries on. The script can wait for the animation with STCF bit `0x20`. Steam opcode `0x278` is a stock WoH.exe opcode [code], but its handler differs from Switch in the opacity it sets, in window policy 2 and in its easing and step handling (see Differences).

Source spelling: `_STMA(3,1)`.

## Operands

| Operand | Switch build | Steam build |
|---|---|---|
| 0: slot | Sprite slot, 0 to 39, default 0 [code]. | Sprite slot, 0 to 63. A higher value makes the handler return without a request [code]. |
| 1: animation id | Authored animation id. A positive id starts the animation. A nonpositive id clears the slot's animation [code]. | Same. A nonpositive id sets the clear flag and returns [code]. |
| 2: window policy | Whether the message window closes. Values 1, -1 and 2 are used. Other values skip the window test [code]. Default -1 [inferred]. [knife] It also sets F1103, which hides the text until the next message. | Same values. 1 closes the window at once. -1 closes it when the fade is idle and no registered animation is running. 2 does not close it. Other values do nothing [code]. |
| 3: start offset | Read as an integer, 0 when absent, then stored as a halfword clamped to 0 or more (T `0x92e58`) [code]. Units not established. | Stored in the request as given, at `+0x188`, and passed to the animation start [code]. Units not established. |
| 4: extra flags | Not read [code]. | Two flag bits, stored in the request at `+0x18c` (bit 0) and `+0x190` (bit 1) [code]. The compiler's three-argument form supplies zeros for the tail [data]. |

## Using it

Examples:

- `_STMA(3,1);` starts animation 1 on slot 3, with the window policy and start offset left empty.
- `_STMA(36,839,2);` starts animation 839 on slot 36 and applies window policy 2. [data] This form appears in the corpus, shortly before a policy-2 `_FADS` in dump/scr0074.txt.

Traps:

- [code] Starting an animation does not complete a wait. To wait for it, use STCF bit `0x20` (T `0x33ce0–0x33d0c`).
- [code] On Steam, window policy 2 leaves the window open, while policy 1 closes it at once. On Switch, policy 2 closes the window when the fade value is 0 and the config byte at `+0x63` is 1.
- [code] On Switch, policy -1 never closes the window while that config byte is 1. The byte is 1 by default and script and message code do not write it.
- [code] On Switch the id is stored as a halfword. An id above the table size, such as 101960 in dump/scr0344.txt, reads back as -29112 and the evaluator exits before any lookup. [inferred] The slot's previous motion stops.
- [code] A slot created at opacity 0 stays hidden under Switch's STMA until an STGS fade, because the start does not write the opacity. On Steam the slot is set to fully opaque when the animation starts (see Differences).
- [data] Corpus: 117 calls carry an explicit policy 2, all with a positive id. 250 carry policy 0 and 17 use the empty default.

## Switch build

[code] T dispatch `0x79844–0x79854` calls `0x96d30`. The window policy test runs first (`0x96d64–0x96dec`), before operands 0 and 1 are read. Dispatch returns 0 and does not wait.

[code] A positive id is written to saved state at `+0xc34 + slot*12` and to live state at `+0x14c + slot*0x24c` (`0x96e78–0x96ef4`). The time resets through `0x92e50`, and the first evaluation runs at once (`0x951f0`).

[code] Starting an animation never writes the slot opacity. The evaluator's opacity block runs only when field-mask bit 14 is set. With that bit clear, the slot's opacity is untouched.

### Keyframe fields

[code] Fields a modder is most likely to need, as the Switch evaluator reads them:

- Field 1 is easing. Field 2 is the interpolation mode. Field 5 is opacity.
- Fields 22 and 23 are the variant X and Y. The evaluator builds `<name>_XX_YY` for the current frame and resolves it by name.
- Field 17 is the blend selector. A value of 0 becomes -1 (the default draw). A value of 8 becomes -1 while the opacity is below 1.0.
- Fields 15 and 17 to 27 are step fields. Their value holds from one key until the next.
- -32767 means the field has no value at this key and stays at its last value. -32766 means the field ignores this key and keeps moving to the next one with a value. See [the animation table](../../formats/animation-table.md#sentinels).

[code] Easing 3 is ease-out quadratic (T `0x93740`). See [easing curves](../easing.md).

[data] 8,849 of 24,192 animations key field 17.

### Timing and loops

[code] Times in the [animation table](../../formats/animation-table.md) are milliseconds: the evaluator multiplies its 60 Hz tick count by 50/3 (`0x952a8–0x952c0`). Past the animation's duration D with loop point L, time wraps: `t' = t mod D` when L = 1 or L ≥ D (then mod `max(D,2)`), otherwise `t' = L + (t - L) mod (D - L)`.

[code] A nonzero halfword at `[[0x351620]]` plays the animation backwards.

## Steam build

[code] Opcode `0x278` maps to S `0x140104c70`. It pops five operands: slot, animation id, window policy, start offset and extra flags, in that order. Every path returns zero, so the script goes on (`0x14010508d`, `0x1401051b6`, `0x1401051f3`). A slot of 64 or more, negative slots included, returns after the window policy has run (`0x140104d5c`).

### Window policy

[code] Policy 1 writes the window request at once (`0x140104d24`). Policy -1 writes it only when the fade state is idle, that is, `[msg+0x2cc] == 0` or `[msg+0x2dc] <= 0`, and the helper at `0x1400a1060` returns 0 (`0x140104ce6–0x140104d22`). Policy 2 and every other value skip the request (`0x140104ce4`).

[code] The request sets the native window context at `+0x2a0`: `+0x40` to `0x10001`, `+0x38` to 0, `+0x34` to -1, `+0x2c` to 1 and `+0x4` to 1 (`0x140104d24–0x140104d52`).

### Request and start

[code] A positive id writes the slot's animation request. The request holds the slot, the id at `+0x184`, the start offset at `+0x188`, the flag bits at `+0x18c` and `+0x190` and the pause and reset fields at `+0x194` (`0x140104e04–0x140104e3d`). A nonpositive id sets the clear flag at `+0x180` and returns (`0x140104e44`).

[code] The start offset is passed to the animation start at `0x140143bd0` as its fourth argument. Inside, the value is compared with 1 and converted to a float (`0x140143d10`, `0x140143d2b`).

[code] The start sets the slot's opacity to 0x10000 (fully opaque, in 16.16 fixed point) before the first evaluation (`0x140104e6b`).

[code] After the request, the handler preloads variants. When the animation's X or Y variant field is keyed and spans at least 2 values, it loads every registered `<name>_XX_YY` in the rectangle from the smallest to the largest key value. Unregistered names are skipped (`0x14014767f–0x14014777b`).

[data] Scene dump/scr0409.txt, statement 488, `_STMA(3,11478)`, moves `img0076` from `_06_06` to `_33_00` over 400 ms. Its rectangle covers 196 registered variants.

### Field 17 and steps

[code] Mahoyo evaluates field 17 under the same mask bit, passes the value through the blend converter, and writes the slot's selector when it differs. The converter (S `0x1400a1830`) keeps 0 to 25 as they are and turns any other value into 0, the plain draw.

[code] Steam's step test covers fields 15, 17 to 21 and 24 to 26 (S `0x1400a427a–0x1400a4287`).

## Differences

[code] Opacity: stock Steam sets the slot to fully opaque when an animation starts. Switch leaves it unchanged. A slot that a script creates at opacity 0 and then animates appears at full opacity on Steam until its own fade.

[code] Window policy 2: Switch closes the window when the fade value is 0 and the config byte is 1. Steam never closes it on policy 2.

[code] Easing: Steam's walk tests only field 1, so it can take easing from a key that has no value for the animated field (S `0x1400a4149–0x1400a4199`). Switch skips -32766 keys.

[code] Trailing -32766: Switch returns the last real value. Stock Steam returns the caller's default, which is the slot's last written opacity (S `0x1400a40e4`).

[code] Stepped fields: Switch holds fields 15 and 17 to 27. Steam's step test covers only some of them, so it interpolates fields 22, 23 and 27 unless the key's mode is 2.

[code] Loop with L = 1: Steam's period is D - 1 where Switch's is D.

[code] Variant loading: Switch resolves variants by name during evaluation, with no rectangle preload. Steam loads the whole rectangle before the animation.

[data] Blend selector: the same number does not always look the same. Steam's selector 1 is brighter than Switch's, and Steam's 11 is the match for Switch's 1. See [STBR](STBR.md#differences).

## Usage

[data] 24,333 calls in the corpus, 2,405 of them early. The common adjacency is STMA → STMA → STMA (4,791). Example: dump/scr0001.txt, statement 80, `_STMA(3,1);`, after FADS and before another STMA.

## Unverified

[inferred] The units of the start offset on both builds, and what the extra flags do beyond their storage, are not settled.

[inferred] Completion after a pause or skip, and save and load behaviour on both builds, are not compared.
