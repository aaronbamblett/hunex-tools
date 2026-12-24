# SGMA

Records what a sprite slot currently shows into one frame of an animation. A later STMA that plays that animation then shows the captured picture. The command makes no wait and plays no audio. The Steam build has a handler for opcode `0x279` [code], which captures only the first frame, so a nonzero frame offset is lost there (see Differences).

Source spelling: `_SGMA(2,22551)`.

## Operands

| Operand | Switch build | Steam build |
|---|---|---|
| 0: slot | Slot whose state is captured | Slot. The stock recipe takes two fields. |
| 1: animation id | The animation whose frame is written | The capture id, stored in slot `+0x19c` |
| 2: frame offset | Added to the animation's start to choose the frame. Default 0 when missing or empty. | No field in the stock recipe. The stock sync uses the boundary of the id only. |

## Using it

Example: `_SGMA(2,22551);` captures slot 2 into the frame of animation 22551 at offset 0. Playback then needs `_STMA` on that animation.

Traps:

- [code] On Switch the command writes a frame of a later animation (`start(id) + offset`). It does not start that animation.
- [code] On stock Steam only the first frame is captured. A nonzero frame offset is not honoured.
- [data] Corpus: 109 calls, 9 of them in scr0001 to dump/scr0123.txt.

## Switch build

[code] T `0x97960` reads the slot, the animation id and the frame offset. A missing or empty offset is 0. The handler captures the slot state into the mutable animation frame `start(id) + offset`, using the boundary lookup at `0x976c0`. The write is at `0x979e0–0x97a20`.

[code] The command changes a later animation's frame data. It does not start or wait for that animation, and it requests no audio.

## Steam build

[code] Opcode `0x279` → S `0x140105200`. The handler takes two values, the slot and the capture id. A slot above 63 stores nothing. Otherwise it stores the capture id at slot `+0x19c`, sets the dirty flags at `+0` and `+0x17c`, and returns zero (`0x14010522b–0x14010528d`). It writes no frame offset: the only value it stores is the capture id.

[code] The sync consumer (`0x14014956a`, `0x140149578`) calls the frame writer at `0x1400c1380`. The frame writer uses the boundary of the id only (`0x1400c1395`).

[code] The compiler recipe `_SGMA:0` accepts two fields.

[data] Mahoyo: 19 calls. `raw/1_5.chs` (assembly-dump line 1977). These are static counts, not reachability.

## Differences

[code] Stock Steam captures only the first frame (S `0x1400c1395`). On Switch the handler writes the frame directly. On Steam the capture is deferred through a slot request that the sync consumes later (T `0x979e0`; S `0x140105200`, `0x140149578`).

[inferred] Multiple captures before a sync, save and load between the request and its consumption, and out-of-range frame offsets may behave differently. The Steam packing range does not show the frame bounds.

## Usage

[data] 109 occurrences in the corpus, 9 of them in scr0001 to dump/scr0123.txt, across 549 scripts. Example: dump/scr0003.txt, statement 1209, `_SGMA(2,22551);`. Nearby commands: VCWT → WTTM → SGMA → STMA → WKST. These are static occurrences, not execution counts.

## Unverified

[inferred] The captured field set and the behaviour for invalid indices on Switch are not fully enumerated.

[inferred] Capture timing, the full set of copied fields and persistence between capture and playback are not settled. Captures of slot 10 into frames 0 and 1 of animation 10505, played back on slot 7, were not compared with Switch, and neither was a save and load between capture and playback.
