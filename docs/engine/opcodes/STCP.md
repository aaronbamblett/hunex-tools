# STCP

Sets a sprite slot's priority, which decides the order in which sprites are drawn. A higher priority is drawn in front [knife], and 0 hides the sprite [knife]. It stores a value and does not wait, change the picture by itself or play audio. The Steam build has a handler for opcode `0x251` [code]. Steam accepts slots 0 to 63 where Switch accepts 0 to 39, and Steam stores the priority in 32 bits where Switch keeps 16.

Source spelling: `_STCP(1,1)`.

## Operands

| Operand | Switch build | Steam build |
|---|---|---|
| 0: slot | Slot 0 to 39, default 0 | Slot 0 to 63 |
| 1: priority | Priority or order, default 0. Only the low 16 bits are stored. | Stored as a 32-bit dword in the command slot at `+0x9c` |

## Using it

Example: `_STCP(1,1);` sets slot 1 to priority 1. [data] Corpus example: dump/scr0001.txt, statement 49, after a ZY label and before STCH.

Traps:

- [code] The command does not wait. It is a state setter, so it cannot stand in for waiting on movement or visibility.
- [knife] A priority of 0 hides the slot, so a slot set to 0 is not drawn until it gets a priority above 0.
- [code] Switch keeps the low 16 bits of the priority. A value outside the 16-bit range is truncated on Switch and stored whole on Steam.
- [data] Seen in a Switch capture: two slots holding the same priority (7974) in scr0277 drew only one picture, because the other slot's opacity was 0. The tie is not visible in that case.
- [data] Corpus: 51,568 calls, 8,415 of them early. Runs of STCP → STCP → STCP occur 19,390 times.

## Switch build

[code] T `0x79b88` → `0x62710`. The handler prepares the stage snapshot if needed. It writes the low 16 bits of the priority to the saved slot field `+0x234 + 2*slot` and returns 0 (`0x62728–0x627f8`, especially `0x627b4–0x627e4`). Dispatch resumes at `0x76730` without waiting.

[inferred] The write changes later sprite draw ordering. It does not change pixels or sound directly. The same field is set by STCH operand 6 (T `0x61b5c`).

## Steam build

[code] Opcode `0x251` → S `0x140102c80`, registered at `0x14010680d–0x14010681b`. The recipe `_STCP:0` takes two integers and pushes the priority, then the slot. The handler accepts slots 0 to 63, writes the priority as a dword at command slot `+0x9c`, and sets the dirty and update flags (`0x140102ca7–0x140102d01`). It returns 0 (`0x140102d08`).

[code] The stage sync applies the priority through the node vtable and reorders the sprites at `0x14014a1ed–0x14014a22c`. There is no completion task and no audio call.

[data] Mahoyo: 32,083 calls. `raw/1_0.chs@0x158` sets slot 1 to priority 1 before the first STCH at `0x21c`.

## Differences

[code] Switch stores the priority as 16 bits and Steam as 32 bits. Switch accepts 40 slots and Steam 64 (T `0x627ac`, `0x627e4`; S `0x140102ca7`, `0x140102d01`).

[inferred] Behaviour at the 16-bit limits, and how ties are ordered on each build, are not established.

## Usage

[data] 51,568 occurrences in total, 8,415 of them early. Runs of STCP → STCP → STCP occur 19,390 times, and sprite creation often follows. Example: dump/scr0001.txt, statement 49, `_STCP(1,1);`. These are static occurrences, not execution counts.

## Unverified

[inferred] Ordering when two visible slots share a priority, and when the priority lies beyond the 16-bit limits (T `0x627e4`; S `0x14014a205`). Overlap two visible slots, give them equal priorities and then boundary priorities, and compare the drawn order and stored values on both builds.
