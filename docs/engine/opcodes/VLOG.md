# VLOG

VLOG attaches a voice clip to the next message without playing it, so the message history replays that voice. Scripts use it so the player can hear a line again from the log. The statement does not wait.

Source spelling: `_VLOG(v_0001);`.

## Operands

| Position | Meaning | Unit or values | Default |
|---|---|---|---|
| 0 | Voice | voice name, as a symbol [knife] | none |
| 1 | Second value | accepted by the Steam recipes as a number or a name; ignored by the Steam handler [code] | none |

## Using it

Example: `_VLOG(v_0001);` marks voice `v_0001` for the next message. When that message starts, the backlog and the replay use this voice, and no sound plays at that time.

Traps:

- [knife] VLOG does not play the voice. A voice set by VPLY plays at the next message start, and VPL2 plays at once. VLOG does neither.
- [knife] On the Witch build the command does not mark the voice as heard, so the history does not count it.
- [code] On Steam the second operand is removed from the stack and not used, so any value there has no effect.

## Switch build

[data] Tsukihime's Switch build has no dispatch for the code and no uses.

[code] The Mahoyo Switch build dispatches VLOG at W `0x57c44` (its compare branches to `0x57c6c`, which calls `0x128fe0` and `0x3b490`). The helpers are not traced on this page.

[knife] Knife's Witch path does not note a heard voice, and it sets a flag so the next message start makes the voice the replay and backlog voice.

## Steam build

[code] Opcode `0x1a8` (recipes `_VLOG:0` and `_VLOG:1`, two operands, call 424). The handler is at S `0x140108b20`.

[code] The first value popped is the voice name, decoded by a helper. The second value is popped and discarded.

[code] The handler then makes engine calls. One path returns 1 and another returns 0. Which path a normal VLOG takes is not settled [inferred].

## Differences

[knife] The Switch build sets the replay flag and does not play the voice. The Steam handler's effect on the backlog and replay is not settled, so the two builds cannot yet be compared.

## Usage

[knife] Knife's command table records 18 uses in the Witch corpus. This is a static count, not an execution count.

## Unverified

[inferred] Whether the Steam handler marks the voice as the backlog and replay voice, as the Switch build does, and which return path is the normal one.
