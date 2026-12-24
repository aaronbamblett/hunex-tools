# STRT

Rotates a sprite slot's image from a starting angle to a target angle, over a duration in milliseconds if one is given. Angles are in hundredths of a degree, so 9000 is a quarter turn. The rotation carries on over later updates, and the command does not wait. The Steam build has a handler for opcode `0x247` [code]. The two builds differ in the default for an omitted starting angle and in what they do with operands 5 and 6 (see Differences).

Source spelling: `_STRT(0,0,0,0,0)`.

## Operands

| Operand | Switch build | Steam build |
|---|---|---|
| 0: slot | Slot 0 to 39, default 0 | Slot |
| 1: initial angle, hundredths of a degree | Default: the saved angle at `+0x284`. An explicit empty value compiles to a retain-state sentinel. | Absent compiles to 0. An explicit empty value compiles to `0x80000000`. |
| 2: target angle, hundredths of a degree | Default 0. Becomes the saved angle. | Retained as the target |
| 3: duration, milliseconds | Default 0. Converted to `trunc(60*n/1000)` ticks. | Retained as the duration |
| 4: [easing number](../easing.md) | Stored at live `+0x82` through `0x33890`. | Retained as the selector |
| 5: auxiliary control | Default 0. Stored through setter `0x33990` (`0x628ac–0x62a10`). | Popped and discarded |
| 6: auxiliary control | Default 0. Stored through setter `0x33990`. | Popped and discarded |

## Using it

Example: `_STRT(0,0,0,0,0);` sets slot 0 to angle 0 at once. `_STRT(0,4500,4500,0,0);` sets it to 45 degrees at once, and `_STRT(0,0,4500,1000,0);` turns it from 0 to 45 degrees over one second.

Traps:

- [code] A duration of 0 applies the target at once. The zero-duration setter (`0x33990–0x33a14`) clears the delta, and on Steam the sync applies the target at once (S `0x140149f77–0x140149fa4`).
- [code] On Switch an omitted starting angle keeps the saved angle. On Steam it becomes 0. A script written for one build can start from a different angle on the other.
- [code] An explicit empty starting angle is a retain-state sentinel on Switch and the value `0x80000000` on Steam. The two builds do not treat it the same way.
- [code] Operands 5 and 6 do something on Switch, but Steam discards them. The Switch effect of those controls is not established (see Unverified).
- [data] Corpus: 21,683 calls. Every call sets the starting angle and the target angle to the same value with duration 0. Operand 5 is an explicit 0 in one call and absent in the rest, and operand 6 is absent in every call. Slots are 0 to 39.

## Switch build

[code] T dispatch jump table `0x235646`, entry 19, reaches `0x79720`, then `0x62800`. The handler sets the target, the starting angle, the duration and the controls, then returns 0 (`0x62a14–0x62a2c`). Dispatch continues at `0x79728`.

[code] The setter at `0x33990` stores the starting-minus-target delta at `+0x6c`, the target at `+0x50`, the controls at `+0x72` and `+0x74`, and the timer at `+0x84` and `+0x86`.

[code] Render converts the centidegree angle with `trunc(angle*32768/18000)` (T `0x34708–0x34764`). The rotation runs over later updates. It does not wait and starts no audio.

[inferred] The command is separate from the region and clip rotation of STRR (the clip rotation).

## Steam build

[code] Opcode `0x247` → S `0x140102920`, registered at `0x1401067e3–0x1401067f1`. The seven-field recipe is `_STRT:0`. Trailing fields default to 0. The handler pops seven fields. It keeps the starting angle, the target angle, the duration and the selector at request fields `+0x154`, `+0x158`, `+0x15c` and `+0x160`. It consumes the last two popped values without storing them (`0x14010292f–0x140102997`, `0x140102aaf–0x140102ada`).

[code] Angles pass through a float multiply, divide, truncate and sign extension, then convert to degrees as `-q*180/32768` with the sign inverted (`0x1401029e6–0x140102aaf`). The constants are 32768 (`0x1402857d0`), 18000 (`0x1402857c4`), 180 (`0x140285558`) and 1/32768 (`0x140284fb4`). The request state is at `+0x14c`. The handler returns 0 (`0x140102ae6`), and the sync applies the rotation later (`0x140149f16–0x140149fa4`).

[data] Mahoyo: 18,916 occurrences. `raw/1_0.chs@0x264` supplies seven zero fields after STCH and before STGS.

## Differences

[code] An omitted starting angle is the saved angle on Switch and 0 on Steam. An explicit empty value is a retain-state sentinel on Switch and `0x80000000` on Steam.

[code] Switch consumes operands 5 and 6. Steam discards them (T `0x6299c–0x629dc`; S `0x140102988–0x140102ada`).

## Usage

[data] 21,683 occurrences in total, 3,157 of them early. The common neighbours are STCH → STRT → STCP (4,861 occurrences) and STCH → STRT → STGS (2,988). Example: dump/scr0001.txt, statement 51, `_STRT(0,0,0,0,0);`. These are static occurrences, not execution counts.

[data] Across the corpus, the starting and target angles each take 4,840 distinct values.

## Unverified

[inferred] What operands 5 and 6 do on Switch, and whether an angle past a full turn wraps. [knife] stores the target without wrapping it.
