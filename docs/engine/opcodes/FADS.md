# FADS

FADS starts a screen transition: a crossfade between the old and new picture, a cut, or a mask wipe for selected effects. The script waits for the transition to finish before the next line of text. Scripts use it to change the picture between scenes.

Source spelling: `_FADS(mode,duration,selector,policy)`, for example `_FADS(0,600,0,0)`.

## Operands

| Position | Name | Meaning | Values and default |
|---|---|---|---|
| 0 | mode | Transition mode: 0 crossfade, 1 cut, 2 wipe through a rule mask [knife]. Mode 1 does not restart a transition that is already running [code]. | Default 0. The corpus uses 0, 1 and 2; the mode 2 use is the wipe in `scr0388` [data]. |
| 1 | duration | Authored transition length. | Default 0, in milliseconds [inferred]. A value below 1 starts no fade [code]. |
| 2 | selector | Effect selector. On a mode 2 wipe it names the mask `RULE_nn`, where nn is the selector. | Default 0. Source values run 0 to 49 [data]. Selector 29 is `RULE_29`, a top-to-bottom wipe [data] seen in a Switch capture. |
| 3 | policy | Message-window policy: whether the text window closes for the transition. | Default -1. See Using it. |
| 4 | Steam field 4 | Stored on the Steam transition task at `+0x80`. | Steam default 256 [code]. Switch meaning unknown [inferred]. |
| 5 | Steam field 5 | Chooses the Steam input mask: value 1 gives `0x11`, any other value gives `0x32` [code]. | Steam default 0 [code]. Switch meaning unknown [inferred]. |

## Using it

For a scripter, the rules are these. Use mode 1 for a cut, which changes the picture at once. Use mode 0 for a crossfade over the old page, with the duration in milliseconds. Use mode 2 with a selector for a mask wipe, where the selector names the mask. Policy decides what happens to the text window: policy 1 always hides it, policy 0 keeps it, and the defaults -1 and 2 close it only in some cases. On Switch the default -1 keeps the window, and policy 2 closes it when the fade is idle. On Steam the default -1 closes it when the fade is idle and the duration is 2 or more, and policy 2 never closes it [code].

Example: `_FADS(0,600,0,0)` makes a 600 ms crossfade and keeps the message window [code] (Switch T `0x603b8–0x60414`). A 600 ms mode 0 fade in scr0008 (`_FADS(0,600,0)`) ran 16 frames at 30 fps [data] seen in a Switch capture.

- Statements after FADS do not run until the transition ends. On Switch the FADS statement hands itself back to the dispatcher each frame until the transition finishes (T `0x7cd6c–0x7cd7c`) [code] [knife]. The next line's first glyph appears at the fade end [data] seen in Switch captures (scr0302, scr0008).
- Duration 0 with mode 0 runs no fade [code] (Switch T `0x2f3c0–0x2f3c8`; Steam S `0x14014ca7d`). [knife] An instant FADS of a changed stage lets the next command run four frames later, with the new picture visible from the third frame.
- On Steam the stock resource table holds 15 selectors, 0 to 14. Selectors 15 and above, and negative selectors, skip the table lookup and carry on with the window-policy code [code] (S `0x1400ff681–0x1400ff698`).
- A zero-duration mode 1 call after a running transition is harmless on Switch [code] (T `0x60418`, T `0x2f418–0x2f430`). Steam creation tears down running transition records [code] (S `0x1401460c0`, teardown S `0x140146440`), so such a call can end a running Steam fade early [inferred].

## Switch build

[code] T dispatch `0x76978–0x769cc` recognizes FADS and enters a multi-update transition state machine. It reads skip/control state through `0x3515d8`, scene state through `0x351620`, and phase bytes `0x1354e58/+4/+8`. It checks pending slot resources using `0x2f2d0` and readiness through `0xb54f0`, then calls the core `0x602c0` (T `0x7c9c0–0x7ca74`). Retry paths restore the current statement with `x26=x23` at `0x7cd78`; the handler yields while a slot change or readiness check is pending.

[code] Core `0x602c0–0x604ec` parses operand 0 (mode, default 0), operand 1 (duration, default 0), operand 2 (selector, default 0) and operand 3 (policy, default -1), then commits scene state through `0x5d610`. The core forwards operands 0 and 1 at T `0x60488–0x6048c`; T `0x2f3c0` stores the duration at `0x462b10` and the mode at `0x9e52d4`.

### Window policy

[code] Policy 1 always suppresses the message window (T `0x60410`). Policies -1 and 2 suppress it only when the duration is at least 2 and the fade slope at `load64(0x351610)` is 0. Policy -1 also needs the byte at `load64(0x351448)+0x63` to be 0; policy 2 needs it to be 1. Every other policy keeps the window (T `0x603b8–0x60414`). STMA's handler (T `0x96d64–0x96dec`) runs the same test without the duration term.

[code] The `+0x63` byte is a Config-screen field, not message state. Its default is 1 (T `0x2b9f0–0x2b9f4`). No script or message path writes it; the only readers are the Config screen builder and its mirror store [inferred]. With the default, policy -1 never closes the window and policy 2 closes it when the fade is idle.

[code] The slope is the float CLO4 computes at T `0x7c89c`, stores at `0x7c8a8` and compares at `0x7c43c`.

### Fade timing and readiness

[code] Switch's fade clock counts from readiness. A pending slot-resource load holds the statement. With nothing pending, readiness T `0xb54f0` must succeed before the core runs; a false result retries the statement (T `0x7cd6c`). The authored fade starts on a later scene update: T `0x3f210–0x3f224` calls T `0x4c670` when `[0x462b10] >= 1`. T `0x4c670` stores outgoing level `1.0` at `0xa1b22c` and the per-tick step `-16.666/duration` at `0xa1b288`, which update T `0x4a178–0x4a1c4` advances.

[code] While the fade plays, the previously rendered composition is preserved through T `0xa1700(0,1)` and drawn over the new frame, message layer included. A message displayed during the fade is therefore not visible until the fade ends.

[data] Switch's next line types only after the fade ends, in the scr0302 and scr0008 captures: scr0302's first glyph came 7 frames after the fade end; scr0008's came 28 frames after it, with `_CLO3` and `_WTTM(400,1)` in between.

### Wipe mask

[code] Switch feeds the mask draw a linear progress: T `0x4c670` steps the outgoing level by `-16.6667/duration` per 60 Hz tick, and T `0xa1a60` passes `1 - level` as the shader's p with a fixed band `k = 128`.

[data] Selector 29 on scr0388 (`dump/scr0388.txt`, statement 68) is a top-to-bottom wipe over 400 ms in a Switch capture. The top row clears first and the bottom row last, with black about 11 frames after the first change.

## Steam build

[code] H `_FADS:0` in the `hunex-chs` recipes accepts 1 to 6 operands and emits `0x200`, filling defaults 0,0,0,-1,256,0 in source order. S registration `0x1401066bd–0x1401066cb` binds it to `0x1400ff5f0`. The handler pops six values in operand order. The selector (operand 2) is read as a signed value. Values 0 to 14 select one of the 15 names in the stock table (S `0x1400ff67b–0x1400ff698`). Negative values and values 15 and above skip the lookup (S `0x1400ff681–0x1400ff68a`).

[code] The handler then sets the window policy (operand 3) and the task fields: operand 4 goes to task `+0x80` and operand 5 chooses the input mask (S `0x1400ff69f–0x1400ff728`, `0x1400ff844–0x1400ff862`).

[code] It creates a fade task, stores mode and timing at task `+0x58/+0x84`, installs it at interpreter `+0x24e8`, and returns 1 (`0x1400ff728–0x1400ff8b1`). The wait task S `0x14015da40` polls the fade node's handles at task `+0x98/+0xa0` through S `0x14013ff90`. It returns done only when the fade node reports done (S `0x14015db38–0x14015db6f`), so the script resumes at the fade end.

[code] Steam's transition worker S `0x14014c840` picks its curve from the pattern value. Below 0x32 it uses `256 - int(256*(1-q)^0.25)`; from 0x32 to 0x63 it uses `256 - int(16*sqrt(256-E))`; at 0x64 and above it is linear, `E`. The drive is written to `D+0x1c8` (S `0x14014cabd–0x14014cb32`).

[code] Creation S `0x1401460c0` calls teardown S `0x140146440` (at S `0x140146130`). The teardown marks every type-7/8 record on the dispatch list `+0x200` with `+0x2a0 = 1` and frees the pending-list ones on `+0x250` (S `0x140146487–0x1401464d0`).

[data] Corpus: 24,435 opcode `0x200` calls in the Mahoyo raw script corpus. Example: `raw/1_0.chs@0x2fc` pushes 0,256,0,0,0,1 in reverse order, which is mode 1 with zero duration and selector 0, policy 0, and Steam operands 4 and 5 at 256 and 0.

## Differences

[code] With its default Config byte, Switch keeps the window for policy -1, while Steam closes it on a policy -1 fade with no animation running (see Using it). Policy 2 closes on Switch but never on Steam.

[inferred] Switch starts the wipe from a linear band (`k = 128`). Steam's curve depends on the pattern value (see Steam build), so the same selector can look different on the two builds.

[code] Switch mode 1 does not restart a running transition. Steam creation tears down running records (see Steam build).

[data] Source numeric effect operands span 0 to 49 (`dump/scr*.txt:1`). Steam's table covers only 0 to 14, so selectors above 14 do not get a table entry on Steam [code]. A pending fade or resource handle can keep the task alive; unlike WTTM this is not a finite timer alone (S `0x14015da7b–0x14015db3f`).

## Usage

[data] 34,040 lexical occurrences across 549 dumped scripts, of which 6,984 are in scr0001 to scr0123. Common neighbours are STCP before and STCC after (9,979 occurrences). Example: `dump/scr0000.txt:1`, statement 38 (one-based), `_FADS(1,0,0);`, between STCH and WKST. These are lexical occurrences, not execution counts.

[data] Corpus policy counts (lexical, 549 dumps): policy -1 or default 20,749 with duration below 2 and 12,833 with duration 2 or more; policy 0 has 223 and 150; policy 1 has one call (duration 2 or more); policy 2 has 31 and 53.

## Unverified

[inferred] Switch selectors other than 0 and 29 have not been checked in a capture, and skip behaviour during a fade has not been measured.

[inferred] Steam selectors 15 and above: which resource such a fade uses, and whether it completes, is not established.

[inferred] Steam's wipe curve depends on a pattern value, and which operand sets that value is not confirmed.
