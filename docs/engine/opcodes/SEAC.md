# SEAC

SEAC plays a sound effect and, in the same statement, ramps its volume and stereo pan from a start value to an end value over a time. Scripts use it for a sound that swells, dies away or slides across the speakers. The statement does not wait, so the script goes on while the ramp runs.

Source spelling: `_SEAC(0,"SE_01",0,100,0,64,64,500);`.

## Operands

| Position | Meaning | Unit or values | Default |
|---|---|---|---|
| 0 | Channel | channel number [knife] | 0 |
| 1 | Sound | sound name [knife] | none |
| 2 | Loop flag | meaning [inferred] | 0 |
| 3 | Start volume | 0 to 100 on Steam [inferred] | Steam: 100 when negative [code]; Switch: no volume set [knife] |
| 4 | End volume | volume at the end of the ramp | Steam: the start volume when negative [code]; Switch: -1 means no end volume [knife] |
| 5 | Start pan | 0 to 128 [knife] | Steam: 64 when negative [code]; Switch: 64 [knife] |
| 6 | End pan | same range as the start pan | Steam: the start pan when negative [code]; Switch: the start pan [knife] |
| 7 | Time | milliseconds for the ramp [knife] | 0 |

## Using it

Example: `_SEAC(0,"SE_01",0,100,0,64,64,500);` plays sound SE_01 on channel 0 at volume 100, ramps the volume to 0 over 500 ms, and keeps the pan at 64.

Traps:

- [knife] With no sound name and a time, the Switch build queues the statement as a plain channel fade (SEFD) rather than a ramp of a sound.
- [knife] The statement installs no wait, so the script goes on at once.
- [code] On Steam an end value equal to the start value adds no change, and a negative start or end value takes the default in the table above.

## Switch build

[data] Tsukihime's Switch main dispatcher has a site for the code (T `0x792a0`, calling `0x6bb60`). Witch on the Holy Night dispatches it at W `0x59228`, which branches to `0x59230` and calls the handler at W `0x4c810`.

[knife] Knife runs SEAC as three commands together: it sets the volume and pan ramps on the channel, then plays the sound. The defaults follow the table above.

## Steam build

[code] Opcode `0x197` (the recipes `_SEAC:0` to `_SEAC:10` emit it, call 407). The handler is at S `0x140108150`.

[code] The handler pops nine stack values. The first is the channel, which it checks against the channel table. The second is the sound name, decoded by a helper that pops its own entry. The rest come off in this order: a value the script does not supply (the compiler pushes 0), start volume, end volume, start pan, end pan, time, and last the loop flag.

[code] Defaults: a negative start volume becomes 100, and a negative end volume becomes the start volume. A negative start pan becomes 64, and a negative end pan becomes the start pan. When the time is above zero the sound starts at the start values; when it is zero or less it starts at the end values.

[code] The handler then calls into the audio layer to start the sound and set its ramps. It returns 0 on every path it was read along, so the script goes on [code].

## Differences

[code] Switch and Steam both take the same eight operands and do not wait. The defaults for volume and pan differ: Steam uses 100 and 64 when a value is negative, while the Switch table has no volume default [knife].

## Usage

[knife] Knife's command table records 114 uses in the Witch corpus. This is a static count, not an execution count.

## Unverified

[inferred] What the loop flag does on Steam beyond being passed to the audio layer.

[inferred] The curve the Steam audio layer follows between the start and end volume.
