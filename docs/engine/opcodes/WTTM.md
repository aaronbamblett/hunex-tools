# WTTM

WTTM pauses the script for a set time before the next statement runs. It does not start a fade or a sound by itself. A second operand decides whether a key press can cut the wait short. Scripts use it for beats between a picture change and the next line.

On Steam the stock opcode is `0x110`. The Steam compiler's default for the second operand is 1, while Switch's default is 0; see Using it.

Source spelling: `_WTTM(1,1)`.

## Operands

| Position | Name | Meaning | Values and default |
|---|---|---|---|
| 0 | duration | Wait length in milliseconds. | Switch converts it to 60 Hz ticks. Steam defaults to 0 when absent [code]. |
| 1 | interrupt policy | 0: a key press can cut the wait short. 1: key presses are ignored. | Switch default 0 when absent [code]. Steam compiler default 1 [code]. |
| 2 | third field | Switch: when present, it subtracts a saved signed counter (see Unverified). Steam: stored on the task at `+0x64`. | Default 0 on Steam [code]. Meaning on Switch [inferred]. No authored script uses it [data]. |

## Using it

Example: `_WTTM(1000,1);` waits 1000 ms and ignores key presses. `_WTTM(4000,0);` waits up to 4000 ms, and a key press cuts it short.

- A one-operand `_WTTM(n)` means different things on the two builds. Switch uses policy 0 when the second operand is absent [code] (T `0x7cf0c`). The Steam compiler uses policy 1 [code] (hunex-chs recipe `_WTTM`).
- The wait does not start the next audio or fade [code] (T `0x7c614–0x7d00c`). The next statement runs when the wait ends.
- A zero-duration wait is allowed on both builds. Switch stores at least one tick, and Steam stores zero [code] (T `0x7cf00`, S `0x140109523`).
- [knife] WTTM ends the frame's dispatch, so the next command runs on a later frame. The exception is WTTM(0) on Witch on the Holy Night, which does nothing and lets the dispatch go on.

## Switch build

[code] T `0x7c614–0x7c69c` evaluates the first operand as milliseconds and converts it to a 60 Hz count with signed truncation of `3*t/50`. T `0x7cef0–0x7cf04` enforces a minimum count of 1 and stores a halfword at `0x125a4fc`.

[code] When a numeric third field is present, the handler subtracts the saved signed counter through `0x351ab0` (T `0x7ceac–0x7ceec`). The full meaning of that subtraction is unresolved.

[code] The second operand, the policy, is stored as a dword at `0x125a508` (T `0x7cf08–0x7d008`). The handler returns the next statement at `0x7d00c`, but runtime dispatch is gated by counters (T `0x7daf0–0x7db30`). Updates at T `0x7f074–0x7f108` decrement and clamp the signed 16-bit counter. When the policy is 0, an input path can clear it. The statement delays the following script execution. It does not itself start audio or a fade.

[knife] reads the duration as the same whole 60 Hz frame count, with a minimum of one frame. That agrees with the Switch code above.

### Mahoyo Switch

[code] Witch on the Holy Night dispatches WTTM at W `0x5848c`. A match continues at W `0x584a4`. Other names go to the unknown-command path at W `0x57508`.

[knife] reads WTTM(0) in Witch on the Holy Night as doing nothing, so the dispatch goes on. In that build a third argument removes the frames since the last load or rewind, at most 1200 frames, so the wait covers only what is left of its time.

## Steam build

[code] The Steam recipe (hunex-chs recipe `_WTTM`) accepts 1 to 3 operands, defaults them to 0, 1 and 0, and emits opcode `0x110`. The handler at S `0x1401094c0` pops the duration, the interrupt policy and the timing mode. It clamps a negative duration to zero, stores the duration on the task at `+0x60`, and stores the third operand at `+0x64`. It sets the input mask `0x12201` only when operand 1 (the interrupt policy) is zero [code]. It normally installs the task at the interpreter's `+0x24e8` and returns 1 (S `0x14010951a–0x1401095d1`).

[code] The update at S `0x140084280–0x140084574` handles timing mode 1. It adds clock deltas to `+0x78` and completes when that reaches the duration. The mask, input state and the engine's pause state can change progress (S `0x14008432b`, `0x140084370`, `0x14008448d–0x1400844e4`).

[data] The Mahoyo raw corpus has 4,536 calls to opcode `0x110`. Example: `raw/1_0.chs@0xa1c` pushes 0, 1, 1000 in stack order, which is a 1000 ms wait with policy 1.

## Differences

[code] Switch quantizes to 60 Hz and stores signed 16-bit ticks. Steam keeps a nonnegative dword duration (S `0x140109523`). A zero-duration wait therefore runs one tick on Switch and none on Steam. That is under one frame.

[inferred] No authored duration overflows Switch's signed tick count. The longest is 300000 ms, which is 18000 ticks.

[inferred] Steam pause and input state can extend a timer, but this is not an animation-record completion wait (S `0x140084370–0x1400844e4`).

## Usage

[data] 14,828 lexical occurrences across the 549 dumped scripts, of which 2,645 are in scr0001 to scr0123. Eight calls omit the policy. The other 14,820 have two operands, and none has an empty second field. The commonest neighbours are FADS before and WKAD after (877 occurrences). Example: `dump/scr0001.txt:1`, statement 59 (one-based), `_WTTM(1,1);`, between FADS and WTTM. These are lexical occurrences, not execution counts.

[data] Five zero-duration waits appear in the corpus (scr0081, scr0210, scr0242, scr0346, scr0507). The longest wait is 300000 ms.

## Unverified

[inferred] The third operand's meaning on Switch is open. No authored script uses it. Knife limits its subtraction to Witch on the Holy Night, while the Tsukihime code above subtracts it; the two readings conflict.

[inferred] Whether Steam pause and input state can extend a timer, as the Steam update allows, is not compared with Switch.
