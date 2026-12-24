# CLO4

Fades the message out over a duration rather than cutting it. The script does not wait for the fade on Switch. [knife] Knife reads it as fading the text and click icon, and the window is left in place. Stock Steam opcode `0x152` exists, and it takes an optional duration. On Steam the statement does not wait for the fade either.

Source spelling: `_CLO4(1000)`.

## Operands

| Position | Meaning | Values and notes | Default |
|---|---|---|---|
| 0 | Duration | Milliseconds. On Steam, zero closes at once. A negative value closes at once only if the window is open (see Steam build), and otherwise does nothing. [code] | 0 |

On Steam the handler pops exactly one value and applies no default of its own. When the operand is omitted, the compiler recipe `_CLO4:0` pushes 0 in its place. [code]

## Using it

- Use a positive duration to fade the window out over that time. [code]
- The statement does not wait for the fade on Switch. The dispatch ends at this statement, so the next one runs on the following frame. [code] [knife]
- On Switch, the message alpha reaches zero in about half the authored duration. An authored 2000 ms close took 29 frames at 30 fps. [data] seen in a Switch capture.
- On Steam, the close reaches zero at about half the supplied duration. This matches Switch on that path. [inferred]
- The corpus uses this command 978 times, 188 of them in scr0001 to scr0123. Common neighbours are `_PGST` before and `_WTTM` after (38 uses). Example: `_CLO4(1000);` (`scr0001`, statement 2760), between `_MSAD` and `_WTTM`. [data]
- Mahoyo's Steam scripts use the matching opcode 2,996 times. [data]

## Switch build

[code] The handler at T `0x7c3c8-0x7c44c` parses an optional duration (default 0). Alternate execution or skip flags can force an immediate request.

[code] The shared paths at `0x7c728` and `0x7c884-0x7c8ac` write target 0 at `0x125a510`, and a negative slope at `0x125a514`. The slope comes from -16.666666 divided by the duration.

[knife] The value at `0x125a510` is the brightness of the window's content (the text and the click icon). It is separate from the window's own alpha. Knife reads CLO4 as fading that content with the window left in place.

[code] The statement returns the next statement through `0x7d00c`. Closure is asynchronous. [knife] Knife's Switch frame rule also ends the dispatch here (see Using it).

[inferred] This is a timed close. It differs from CLO3, which closes over a fixed 64 ms and sets a suppression flag (T `0x7c394`, `0x7c890`).

### Mahoyo Switch

[knife] Knife reads Mahoyo's CLO4 as not ending the frame's dispatch, so the next statement runs in the same frame. [knife]

## Steam build

[code] Opcode `0x152`, handler at S `0x14010b3b0` (registered at S `0x1400e7793`). The handler pops one value, the duration, and returns 0 on every path, so the script does not wait.

[code] A positive duration. If the dword at `+0x14c` in the state block (reached through the VM (the script interpreter)'s `+0x2508` pointer) is nonzero, the start value is 0x10000 and the duration is the popped value. If it is zero, the start value is -1 and the duration is forced to 0 (S `0x14010b3da` to `0x14010b3e9`). Either way the handler sets the window close request: `+0x2a0`, `+0x2a4` and `+0x2cc` to 1, `+0x2d4` to the start value, `+0x2d8` to 0 (the target), `+0x2dc` to the duration and `+0x2e0` to 0x10001 (S `0x14010b3f1` to `0x14010b426`).

[code] A zero duration takes the immediate-close path (S `0x14010b43b` to `0x14010b46e`). It sets `+0x2e0` to 0x10001, `+0x2d8` to 0, `+0x2d4` to -1, `+0x2cc`, `+0x2a4` and `+0x2a0` to 1, and does not write the duration field.

[code] A negative duration takes the same immediate-close path only if the dword at `+0x14c` is nonzero. If that dword is zero, the handler writes nothing (S `0x14010b430` to `0x14010b439`, `0x14010b478`).

[inferred] The dword at `+0x14c` is read as the window's open state, because a nonzero value gives the 0x10000 start. This is the reading of the branch, not a named field.

[code] The consumer at S `0x14014ab9e` forwards the fields. The interpolation at `0x1400913f8-0x140091410` clamps twice the elapsed time over the duration, so the value reaches zero at half the duration.

## Differences

[code] During a partial close, Steam's restart from full alpha differs from Switch (S `0x14010b3e2`, which sets the start to 0x10000 when the window is open).

[code] On Steam a negative duration does nothing when the window is closed. Switch's negative slope path is separate (T `0x7c884-0x7c8ac`).

## Unverified

- State-dependent branches on Switch: when the current slope is positive, alpha resets to one (T `0x7c428-0x7c44c`). With a nonpositive slope, a new slope is installed only at alpha one (T `0x7c884-0x7c88c`). Otherwise alpha and slope snap to zero (T `0x7c730-0x7c738`). The Switch side of these branches is not checked against Steam. [inferred]
- Interrupted closes on Steam, meaning a close request written while another close is running. The handler overwrites the request fields whatever their state, and how the consumer treats an interrupted request is not traced. Skip and direct modes, and save and load, are also not checked. [inferred]
- Whether duration 1000 reaches zero at 1000 ms or 500 ms on Steam is not measured directly. Compare scr0001 statement 2760 on both engines, recording alpha and the next statement's time, starting from full and partial opacity (T `0x125a510`; S `0x14014ab9e`). [inferred]
