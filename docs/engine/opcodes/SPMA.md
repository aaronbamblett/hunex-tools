# SPMA

Pauses or resumes the sprite animations that are already running. Operand 1 pauses them; any other value resumes them. The Switch build pauses the animations in every slot. The Steam build applies the command only to existing animation records. Steam opcode `0x27a` is a stock WoH.exe opcode.

Source spelling: `_SPMA(1)`.

## Using it

Examples: `_SPMA(1);` pauses the animations, and `_SPMA(0);` resumes them. [data] Corpus example: dump/scr0005.txt, statement 569.

Traps:

- [code] On Switch a paused animation does not advance in time. The time update leaves paused states alone.
- [code] On Switch a paused animation does not hold a script wait. The wait query treats an animation as busy only when it is active and unpaused. Other transform components can still hold the wait.
- [code] On Steam the command applies to existing animation records only, in slots below 64. Records created later are not covered by the command itself.
- [inferred] Whether an animation started after a pause moves or stays put is not established on either build.
- [knife] Operand 1 is read as 1 to pause and 0 to resume, applied to every motion in every layer.
- [data] Corpus: 199 calls, of which 189 pause and 10 resume.

## Switch build

[code] Dispatch T `0x794ec` calls `0x96f90`. Operand 0 pauses when it equals 1 and resumes otherwise (`0x96fd4–0x96fe4`). The handler visits all 40 slots and changes the two per-slot animation states through `0x92e6c`, which stores the pause flag at state +8.

[code] The time update (`0x92e74–0x92e94`) does not advance paused states. The command does not itself wait or request audio. The wait query (`0x33cf4–0x33d0c`) treats an animation as busy only when it is active and unpaused. Other transform components can still be busy.

## Steam build

[code] Opcode `0x27a` → S `0x140105290`. The handler pops a dword and visits the global command records that select a slot below 64 and class exactly `0x20`. It marks the slot dirty at `+0x17c` and stores the operand at `+0x198` (`0x140105322–0x140105334`), then returns zero.

[code] The update at `0x14016b19a–0x14016b1ee` propagates the pause into the animation state at `+0x1c` when no new animation id is supplied.

[code] The compiler recipe `_SPMA:0` is the general integer control recipe.

[data] Mahoyo: 3 calls. `raw/wik_z_3.chs` (assembly-dump line 523). These are static counts, not reachability.

## Differences

[code] Switch visits both animation states in every slot. Steam visits the existing class-0x20 records and stores the raw dword.

[inferred] Steam's type-2 wait branch already has state-flag exceptions, so it is not the case that Steam never recognises paused animations. The exact effect on a later wait is not traced.

## Usage

[data] 199 occurrences, 31 of them in scr0001 to dump/scr0123.txt, across 549 scripts. Example: dump/scr0005.txt, statement 569, `_SPMA(1);`. Nearby commands: PGST → SEFD → SPMA → STCH → FANX. These are static occurrences, not execution counts.

## Unverified

[inferred] Which record causes the pending wait in chapter 4 is not settled. The records behind the pending wait in dump/scr0088.txt, statements 1527 to 1537, were not traced (S `0x14015d610`; T `0x33cb0`).

[inferred] Whether an animation started after `_SPMA(1)` moves or stays put on each build is not established.
