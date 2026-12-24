# CLO3

CLO3 closes the message window, the box that holds the dialogue text. The text fades out over about 64 ms and the script carries on without waiting for it. The next message reopens the window and clears the suppression.

Steam build: there is no stock CLO3 opcode and no CLO3 recipe. A script that uses `_CLO3()` needs a patched executable on Steam. The nearest stock command is CLO4 (`0x152`), which takes a duration in milliseconds.

Source spelling: `_CLO3()`.

## Operands

None. The command takes no operands.

## Using it

Example: `_CLO3();` on its own line, between two messages.

- On Switch the window fades out from its current alpha (opacity). If the window is already closed, nothing happens [code] (T `0x7c394`).
- On Switch the script does not wait for the close [code] (T `0x7c394`, next statement `0x7d00c`).
- Text stays hidden until the next message [code] (suppression cleared at T `0x6dc68`; message rendering suppressed until then, T `0x3ac9c–0x3acc4` [inferred]).
- On Switch, a close from full alpha takes 16.666666/64 per 60 Hz tick, so about 64 ms [code] (T `0x39d20–0x39d40`). From partial alpha it takes less [inferred].
- On Steam, CLO3 is not a stock command. The stock equivalent is CLO4 with duration 128, which completes in 64 ms from full alpha [code] (S `0x1400913f8`).

## Switch build

[code] Operand-free close request at T `0x7c394`: if open-word `0x9e5280` is zero, return immediately. Otherwise clear that word, set closing byte `0x9e5284`, and set message suppression `+0x89e=1`, then return the next statement at `0x7d00c`. It does not wait for closure.

[code] Alpha consumer `0x39d20–0x39d40` subtracts 16.666666/64 per 60 Hz tick from current alpha at `0x9e527c`, clamps to zero and clears the closing byte. The next message clears suppression at `0x6dc68`.

[inferred] Message rendering is suppressed until the next message (T `0x3ac9c–0x3acc4`).

### Reopen fade

[code] The open path in the same function (T `0x39cf0–0x39d04`) adds 0.06 per tick when the closing byte is clear and the open word is nonzero, clamped to 1.0 (T `0x39d08–0x39d0c`). Full alpha lands on the 17th tick, 284 ms from the start of the ramp (`17 × 16.6667 ms`, rounded up).

[code] The retained-line dim starts when the window reaches full alpha. The message renderer advances the dim counter only when suppression is clear and the message alpha equals 1.0 (T `0x3b114–0x3b12c`). Its target is `1.2 × cfg` ticks, where `cfg` is the text-speed halfword: 34 for unread text and 15 for read text by default (T `0x3afd4–0x3b000`, T `0x3af70–0x3af7c`).

[inferred] At the default speed, a read line dims over 18 ticks (300 ms). An unread line dims over 41 ticks (683 ms). Both scale with the configured speed.

[data] In a Switch capture of the reopen (scr0001 statement 544, 30 fps), the first dimmed frame came one frame after the window reached full alpha.

### Retained-line group dim

[data] Switch dims the retained line as one group. A single glyph-run draw (T `0xaa320`) uses s2 = 100/255 for both the fill and the black outline.

### Mahoyo Switch

[data] Witch on the Holy Night has no CLO3 statements. [inferred] Its dispatcher does not route CLO3 to this handler, which has not been traced there.

## Steam build

[code] The stock CLO4 handler (opcode `0x152`, S `0x14010b3b0`) takes an integer duration in milliseconds. It writes close fields `+0x2cc..+0x2e0` and returns 0. A positive-duration request starts from full alpha if the open flag `+0x14c` is set. A request on an already closed window still writes the fields (`0x14010b3da–0x14010b42f`).

[code] Easing `0x10001` (S `0x1400913a0`) evaluates `min(2*elapsed/duration, 1)`, so duration 128 completes in 64 ms from full alpha, matching Switch's per-tick rate (T `0x39d20`).

[code] The open command is opcode `0x153` (CLO6, S `0x14010b480`). When the window is closed it writes start 0, target `0x10000` and easing `0x10000`. An already open window, or a nonpositive duration, skips the fade.

[data] The Mahoyo raw corpus has no CLO3 opcode. CLO4 occurs 2,996 times, e.g. `raw/1_0.chs@0x320`.

### Retained-line dim on Steam

[code] Stock Steam splits the retained line over two layers. The fill is layer 6 and the outline is layer 5. The GPU ramp at S `0x140080cc0` writes layer 6 = `a` and layer 5 = `a*a>>16` (S `0x140080e91`, `0x140080ed1`, `0x140080ef9`). The CPU bake at S `0x140082b20` copies the outline at 217 and the fill at 0x9c. So the outline is dimmed by a different amount from the fill, and a faded outline shows under the fill. Switch's single group dim does not do this [code] [data].

[code] The message layer's alpha is `0x10000 - (0x9c<<8) = 0x6400` (0.390625), against Switch's 100/255 = 0.392157.

[code] Stock Steam has one text speed. The handler computes the glyph step from the Config slider (S `0x14010ac07`, see ZM). Switch keeps separate read and unread speeds.

[code] Stock Steam dims the retained line through message-update phase 3 (S `0x140080cc0`, called at S `0x1400804fa`) without waiting for the window to reach full alpha. Reopening a window can therefore show the retained line dimmed before it settles [inferred].

## Differences

[code] Switch starts the close from current alpha and does nothing when the window is closed. Stock Steam may restart from full alpha, and it still writes close fields when the window is closed (T `0x39d20`, T `0x7c394`; S `0x14010b3e2–0x14010b3e9`). A mid-fade close can therefore brighten the window briefly [inferred].

[code] Switch dims the retained line as one group with its own speed-dependent count. Stock Steam dims its fill and outline separately, as described above, and has one text speed.

[code] Substituting CLO2 for CLO3 on Steam adds a wait that Switch does not have (S `0x14010b386`).

## Usage

[data] 12,208 lexical occurrences across 549 dumped scripts, of which 2,629 are in scr0001 to scr0123. Common immediate neighbours are PGST before and STCH after (2,763 occurrences). Example: `dump/scr0001.txt:1`, statement 544 (one-based), `_CLO3();`, between ZM and SEPL. These are lexical occurrences, not execution counts.

## Unverified

[inferred] The Steam close fields and the 64 ms completion come from the CLO4 handler's stock code and have not been timed in a Steam run.

[inferred] Whether text suppression is restored after a save and load while the text is hidden is not established.

[inferred] The Switch reopen dim timing (1.2 × cfg ticks) is derived from the handler code and has not been measured in a capture.

[inferred] The Steam text-suppression path and its equivalent of the Switch open-word check are not identified.
