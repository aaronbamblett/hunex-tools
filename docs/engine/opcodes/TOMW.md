# TOMW

`_TOMW` holds the script until the movie started by `_TOMP` has finished. It takes no operands and shows nothing itself. On Switch it is a pure barrier and never stops music. On Steam, the stock command can also stop the current background music (BGM) track as the movie ends, fading it out, so a track started before the movie may not play on after it (see Steam build for when that happens). The stock Steam opcode is `0x1c1`.

Source spelling: `_TOMW()`.

## Using it

- [code] `_TOMW` waits for the movie to end. It starts no movie.
- [code] On Steam, the stock barrier's task stops the current BGM track with a fade of 0xbb8 (a 3000 ms fade if that unit is milliseconds, [inferred]) once the movie's player leaves its playing state (S `0x14015662c` to `0x140156685`). A time check in the same task can skip that stop (see Steam build). Scripts that want a track to continue through a movie cannot rely on stock Steam for that. On Switch, `_TOMW` never stops music.
- [knife] `_TOMW` waits only while a movie is playing. With no movie playing it does not wait, but it still ends the frame's command dispatch, so the next command runs a frame later.
- [data] 48 uses in the corpus, 16 of them early, all operandless. Example: `dump/scr0002.txt:1`, statement 87, `_TOMW();`. It follows `_TOMP` at statement 83, with a timer, sprite setup and `_FANX` in between. Graphics cleanup follows the barrier.

## Switch build

T addresses are offsets in the Switch module `main.bin`.

[code] Dispatch at T `0x7706c` to `0x7707c` calls the handler at T `0x7c358`. The handler first checks the execution byte at `0x1354e50`, and yields if it is nonzero. Otherwise it reads the halfword at offset `+0x48` of the local script state (F36, from the script-variable base `0x1251b5a`, reached through the pointer at T `0x351300`). The handler then yields through `0x7d00c` (`0x7c358` to `0x7c37c`). [inferred] A nonzero halfword keeps the statement for another pass, and zero lets the script advance.

[code] The handler makes no calls into the audio or movie code. It always yields at least once, even when the barrier is clear.

### Mahoyo Switch

[code] The Switch build of Witch on the Holy Night dispatches at W `0x57c10`, which branches to W `0x5ed70`. The handler body has not been traced.

## Steam build

S addresses are virtual addresses in the stock Steam `WoH.exe`.

[code] Opcode `0x1c1`, handler at S `0x140106cb0`. It pops no operands, and the hunex-chs recipe `_TOMW:source` calls the opcode with none. It allocates a 0x60-byte task (vtable at S `0x140284000`), stores the VM (the script interpreter)'s sound state pointer and two globals (S `0x1405a06d8` and `0x1405a06d0`) in it, and attaches the task to the VM's `+0x24e8` slot only if that slot is empty (S `0x140106cc7`, `0x140106d57` to `0x140106d60`). It then returns 1, so the script waits. If the slot is already in use, the new task is not attached, though the handler still returns 1.

[code] The task's update at S `0x140156250` runs one state per call, held in the task at `+0x58`. The task reads the movie player through the global at S `0x140596f78` (S `0x1401565a7`), and the native event bits through `0x1405aaf20` (S `0x14015630c`).

[code] State 1 (S `0x1401563e0` to `0x140156584`) writes a BGM record at fixed index 2 of the 0xa8-byte table at state `+0x300`, if the table has more than two entries. The record gets a name constant, volume 64, pan 64, mode 1, flag `+0x48` set to 1 and a fade of 0x3a98 (`+0x54`), then the task moves to state 2.

[code] State 3 checks the player. Its movie state is taken as playing while the player's `+0x7c` is 3 or its `+0xb0` is 1. If the time from the call at S `0x14013d6f0` reaches 0x73097680, the task jumps to state 6, and the stop in state 4 is skipped (S `0x14015659e` to `0x140156626`). Below that threshold, a latch decides whether the task moves on (S `0x1401565f3` to `0x140156626`). When the player is absent, or it is neither playing nor in state 3, the task moves to state 4 (S `0x140156621`).

[code] State 4 is the music stop. The task takes the current BGM record, found at the index in the global at S `0x1405aaf28` (the 0xa8-byte table at `+0x300`), and sets its flag `+0x00` to 1, its stop flags `+0x70` and `+0x74` to 1, and its fade `+0x78` to 0xbb8. It then moves to state 5 (S `0x140156631` to `0x140156685`).

[code] State 5 polls the call at S `0x140160410` on the task's `+0x50` value. A return of 0 moves the task on to state 6. A return of 2 sets the task's result flag and leaves it in state 5 (S `0x140156690` to `0x1401566a2`).

[inferred] The BGM synchroniser at S `0x14016b821` to `0x14016b851` acts on those stop flags, and the name helper at S `0x14005d6f0` is the step that clears the track name. The helper's effect is not traced here.

[data] Mahoyo has one `_TOMW` call, at `raw/opening.chs@0x3b4`, after its single `_TOMP` at `raw/opening.chs@0x2b8`.

## Differences

[code] Steam's `_TOMW` stops the current track with a fade of 0xbb8 when the movie ends, unless state 3 takes its time branch first. Switch's `_TOMW` is a pure barrier and does not stop music.

[inferred] Steam's native task has event, player and audio stages that Switch's short barrier does not. A pending state can delay later dialogue. Exact deadlock conditions are not demonstrated.

## Unverified

- [inferred] Which of state 3's branches a normal movie end takes is not settled. It depends on the time from S `0x14013d6f0` and the threshold 0x73097680, whose unit and meaning are not settled. So whether the stop runs at the end of a movie has not been confirmed for ordinary playback.
- [inferred] The meaning of states 0 and 2, the player fields other than `+0x7c` and `+0xb0`, and the task's end test after state 6 are not settled.
- [inferred] A task not attached because its slot is in use has not been checked for whether the script then waits indefinitely.
- [inferred] Abort, and a movie that has already ended or is missing, have not been checked on Steam. A check would log the local halfword on Switch, and the task and player state on Steam, until the next command runs.
- [inferred] The Mahoyo Switch build's `_TOMW` has not been traced. Its one use is in the opening script, so the stop and barrier behaviour there is not checked.
