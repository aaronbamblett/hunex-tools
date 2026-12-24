# STCL

Moves a sprite slot to a new position. The absolute form sets a start and a target point. The relative form adds offsets to the slot's current position. An optional duration and interpolation selector make the move slide instead of jumping. Stock Steam opcodes exist for both forms: `0x243` for absolute and `0x244` for relative. [knife] Knife also reads STCL as stopping the layer's running motion, which is the animation the STMA clear covers.

Source spelling: `_STCL(0,2,125,13,125,13,0,0)`.

## Operands

Absolute form (eight fields, or nine with a CC anchor on Steam):

| Position | Meaning | Values and notes | Default |
|---|---|---|---|
| 0 | Mode | 0 for absolute. [code] | 0 |
| 1 | Slot | 0 to 39 on Switch, 0 to 63 on Steam. [code] | 0 |
| 2, 3 | Start x, y | Script units: the screen is 480 by 272 with its centre at (240, 136) [knife]. Absent keeps the saved position. [code] | keeps saved |
| 4, 5 | Target x, y | As for start. [code] | keeps saved |
| 6 | Duration | Milliseconds. Switch converts to `trunc(60 × n / 1000)` ticks. [code] | 0 |
| 7 | [Easing number](../easing.md) | 0 is an even pace. [code] The corpus uses 35, a move that overshoots and settles, for a 500 ms slide. [data] | 0 |
| 8 | Anchor (Steam nine-field form) | `CC` in the corpus. [code] | -

Relative form (seven fields, Steam opcode `0x244`):

| Position | Meaning | Values and notes | Default |
|---|---|---|---|
| 0 | Mode | Nonzero for relative. [code] | - |
| 1 | Slot | As above. | 0 |
| 2, 3 | Offset x, y | Added to the saved position. [code] | - |
| 4, 5 | Duration and selector | As above. [code] | -

Example: `_STCL(0,2,125,13,125,13,0,0);` (scene 99, statement 2729) sets slot 0 to (125, 13) at once.

## Using it

- Switch clears the slot's animation ids before it checks the slot number. Steam does not clear them. See Differences. [code]
- Steam's absolute form with an empty start field gets NaN for that field, and the sync then uses the live position. [code]
- The eight-field form appends a null anchor, which stores half the sprite size as the pivot on each axis. Use the nine-field form to pass `CC`. [code]
- Switch's STCL has no anchor operand. The slot keeps the anchor it was created with. [code]
- The corpus has 9 uses. Eight have the eight-field form and scr0514 has the four-field form. Mahoyo has 648 uses: 645 absolute, 3 relative. [data]

## Switch build

[code] Dispatch at T `0x79b7c` calls `0x62260`. The handler clears the saved and live STMA animation ids before validating the slot (`0x62284-0x622fc`; setters `0x92e44` at `0x622c8` and `0x622e4`).

[code] Normal valid slots are 0 to 39. Absolute mode reads initial x and y from operands 2 and 3, target x and y from operands 4 and 5, duration from operand 6 and the interpolation selector from operand 7 (`0x62410-0x62610`). Absent endpoints keep the saved coordinates. An absent duration or selector is 0 (`0x62588`, `0x625e8`, `0x62518`).

[code] Relative mode adds operands 2 and 3 to the saved x and y. It takes duration and selector from operands 4 and 5 (`0x62364-0x6240c`, `0x62680-0x62704`).

[code] Coordinates scale by x640/1280 and y480/720 into saved floats at `+0xa4` and `+0x144`, plus `slot × 4` (`0x62440-0x625d4`).

[code] Duration converts to `trunc(60 × n / 1000)` ticks. The setter at `0x338f0` starts the movement request, with live target at `+0x28` and `+0x2c`, counter at `+0x78` and deltas at `+0xf4` and `+0xf8`. The selector setter at `0x33870` writes `+0x76` and `+0x96` (`0x62610-0x6265c`, `0x338f0-0x3398c`).

[code] The handler returns 0 and dispatch continues (`0x62660-0x6267c`, `0x79b84`). Movement completion is a separate STCF wait on mask 1 (`0x33d10-0x33d2c`). No audio starts.

## Steam build

[code] Absolute eight- and nine-field forms use opcode `0x243`, handler S `0x140102240`, calling core `0x140101f20`. The relative seven-field form uses opcode `0x244`, handler `0x140102350`. Registration is at `0x14010678f-0x1401067b2`. Recipe ids: H `_STCL:seven`, `_STCL:0`, `_STCL:eight`.

[code] The eight-field form appends a null anchor value. The nine-field form supports empty initial fields and the CC anchor. A mismatch between absolute and relative mode is diagnosed rather than resolved to the other form (`0x1401022eb-0x14010232d`, `0x1401023d9-0x1401023ef`).

[code] The absolute core fills missing endpoints from the pending or current state, and from the registry anchor. It writes the request at `+0xd8`, initial and target coordinates at `+0xe4` to `+0xf0`, pivot at `+0xf4` and `+0xf8`, and duration and selector at `+0xfc` and `+0x100` (`0x140101f20-0x140102211`).

[code] The anchor pivot: `B` or `R` give −w, `L` or `T` give 0, and anything else gives −w/2 on each axis. Width and height come from the registry record at `+0x48` and `+0x4c` (`0x140102120-0x1401021ab`). A null anchor stores +w/2 and +h/2 (`0x140102194`).

[code] The relative mode adds converted deltas to the pending target (`0x1401023f4-0x1401024eb`). Slots are 0 to 63. The inspected paths return 0 without installing a wait (`0x140102220`, `0x1401024f9`). They do not clear the STMA request block at `+0x17c` to `+0x198`.

[data] Mahoyo's Steam scripts use the matching opcode 648 times: 645 absolute (`0x243`) and 3 relative (`0x244`).

## Differences

[code] Switch's STCL always clears the animation ids. No matching clear occurs in the Steam position setter paths (T `0x622c8`, `0x622e4`; S `0x140101f20-0x140102239`, `0x140102350-0x140102514`). [inferred] An active Steam keyframe animation may therefore compete with STCL. Not confirmed.

[code] Switch durations and coordinates are quantised ticks and floats. Steam converts coordinates to integer engine units and stores the duration as a dword.

[code] On Switch, out-of-range slot numbers can be indexed before the guard runs, so the 0 to 39 check does not prove the access is safe. [code]

## Usage notes

[data] Corpus examples: the 500 ms selector-35 move in scr0529, and the instant move in scr0138 statement 2078 (`_STCL(0,14,240,136,240,136,0,0)`, followed by `_STMA(14,3490)`).

## Unverified

- Coordinate rounding on Steam, and whether the STCF wait completes at the same frame as on Switch. [inferred]
- Implicit cancellation of a live animation by STCL, in downstream consumers. The corpus has no site where STCL cancels a live animation, so the clear cannot be observed. [inferred]
- The Steam effect of a live `_STMA` animation on the same slot, when STCL moves it, has not been compared with Switch.
