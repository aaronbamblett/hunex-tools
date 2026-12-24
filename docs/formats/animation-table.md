# Animation tables

`STMA` starts one of these keyframe animations on a sprite slot. Each animation id leads to a run of 64-byte keyframes that set position, zoom, rotation, opacity, clip, blend and other fields over time. This page gives the table locations, the keyframe layout and how an id finds its keyframes, so you can read or write an animation.

The same id is a different motion in each game. See [Differences](#differences).

Marks are as in the [engine README](../engine/README.md#how-to-read-a-command-page): `[code]`, `[data]`, `[inferred]` and `[knife]`.

## Where the tables are

T and W are offsets in the decompressed Switch main module. S is a virtual address in `WoH.exe`. The S addresses are from the Steam build before its latest update, as the [addresses](../engine/README.md#addresses) section notes.

| Table | Tsukihime Switch (T) | Mahoyo Switch (W) | Mahoyo Steam (S) |
|---|---|---|---|
| Animation ids | 1 to 24,192 | 1 to 8,372 | 1 to 8,372 |
| Keyframes | 71,905 records of 64 bytes at `0x54c940` | 28,141 records of 64 bytes at `0x459770` | 28,141 records of 64 bytes at `0x1403c68a0` |
| Cumulative frame ends | 24,192 u32 at `0x296388` | 8,372 u32 at `0x27d570` | No array. Compiled accessor at `0x1400a8800` |
| Durations | 24,192 i32 at `0x27e988` | 8,372 i32 at `0x2752a0` | No array. Compiled accessor at `0x1400a5c50` |
| Field masks | 24,193 u64 at `0x24f580`, indexed by id | 8,373 u64 at `0x264cf8`, indexed by id | 8,373 u64 at `0x14026cae0`, indexed by id |
| Loop points | Compiled function at `0x970a0`. Knife's table has 2,027 entries | Compiled. Knife's table has 585 entries | Compiled accessor at `0x1400a44d0` |
| Easing flag | Id 9999 only (function at `0x97060`) | Knife's list of 36 ids | Compiled accessor at `0x1400a43f0`, a set of ids |

Marks: the T and W addresses, record counts and field-mask counts are `[data]`. The S accessor addresses, and the T function addresses for the loop point and easing flag, are `[code]`. The loop and easing-flag lists are `[knife]`.

The Switch ends and durations are plain 4-byte arrays, indexed by `id - 1`. The masks are indexed by `id`, with entry 0 unused and zero.

## Keyframe layout

A keyframe is 64 bytes, little-endian. The first 4 bytes are the time. Fields 1 to 7 are 16-bit values from offset 4, field 8 is a 32-bit value at offset 20, and fields 9 to 27 are 16-bit values from offset 24. Field `n` is at offset `2n + 2` for `n` from 1 to 7, and at offset `2n + 6` for `n` from 9 to 27. The 2 bytes at offset 18 and the 2 bytes at offset 62 are zero in every T record `[data]`.

Field numbers and names follow knife. Fields 1, 3, 4, 5, 8, 9, 10 and 27 are confirmed in T records by their values and units. The rest are knife's names `[knife]`, checked for shape but not for effect.

| Offset | Field | Type | Meaning | Unit or values | Mark |
|---|---|---|---|---|---|
| 0 | time | i32 | Time of this key | Milliseconds. See [Timing](#timing-and-loops) | `[code]` `[data]` `[knife]` |
| 4 | 1 | i16 | Easing number | See [easing curves](../engine/easing.md) | `[code]` `[data]` |
| 6 | 2 | i16 | Interpolation mode: 0 linear, 1 natural cubic spline, 2 hold | 0, 1 or 2 | `[knife]` `[data]` |
| 8 | 3 | i16 | x position | Script units: 480 by 272 screen, centre 240 | `[data]` `[knife]` |
| 10 | 4 | i16 | y position | Script units: centre 136 | `[data]` `[knife]` |
| 12 | 5 | i16 | Opacity | 0 to 255. Values above 255 clamp | `[knife]` `[data]` |
| 14 | 6 | i16 | Pivot x | Not settled | `[knife]` |
| 16 | 7 | i16 | Pivot y | Not settled | `[knife]` |
| 20 | 8 | i32 | Rotation | Hundredths of a degree: 9000 is a quarter turn | `[data]` `[knife]` |
| 24 | 9 | i16 | Zoom x | Thousandths: 1000 is full size | `[data]` `[knife]` |
| 26 | 10 | i16 | Zoom y | Thousandths: 1000 is full size | `[data]` `[knife]` |
| 28 | 11 | i16 | Clip x0 | Not settled | `[knife]` |
| 30 | 12 | i16 | Clip y0 | Not settled | `[knife]` |
| 32 | 13 | i16 | Clip x1 | Knife rounds down to even | `[knife]` |
| 34 | 14 | i16 | Clip y1 | Knife rounds down to even | `[knife]` |
| 36 | 15 | i16 | Clip mode | Step. 1 to 6 insets the clip | `[knife]` |
| 38 | 16 | i16 | Clip inset | Pixels at 1920 by 1080 | `[knife]` |
| 40 | 17 | i16 | Blend selector | Step. See [STMA](../engine/opcodes/STMA.md) | `[knife]` |
| 42 | 18 | i16 | Fill mode | Step | `[knife]` |
| 44 | 19 | i16 | Fill colour, red | Step | `[knife]` |
| 46 | 20 | i16 | Fill colour, green | Step | `[knife]` |
| 48 | 21 | i16 | Fill colour, blue | Step | `[knife]` |
| 50 | 22 | i16 | Image variant X | Step. Name is `<name>_XX_YY` | `[knife]` |
| 52 | 23 | i16 | Image variant Y | Step. Name is `<name>_XX_YY` | `[knife]` |
| 54 | 24 | i16 | Scale factor, name not known | Knife applies value / 255 + 1 | `[knife]` |
| 56 | 25 | i16 | Scale factor, name not known | Knife applies value / 100 + 1 | `[knife]` |
| 58 | 26 | i16 | Grain | Step | `[knife]` |
| 60 | 27 | i16 | Priority | Step. Sets draw order. 518 in key 761 of Tsukihime id 344 | `[knife]` `[data]` |

Bit 14 of the field mask enables opacity (field 5) `[knife]`. The other mask bits are listed in knife's `motion.rs` gate table `[knife]`.

## Sentinels

Two special values stand in for a real one. They do different things to the motion.

| 16-bit field | 32-bit field (time, rotation) | What happens at this key |
|---|---|---|
| -32767 (`0x8001`) | -100001 | The field has no value here and stays at its last value up to this key. Most fields of most keys hold this. |
| -32766 (`0x8002`) | -100000 | The field ignores this key. It keeps moving from the last key with a value to the next one, straight through. |

- `[code]` `[knife]` If every later key is -32766, the field stays at its last real value (T `0x95008`).
- `[code]` The easing for a field comes from the nearest earlier key that has an easing number and is not -32766 for that field (T `0x950b8`). The interpolation mode is found the same way (T `0x951b4`).
- `[data]` 1,515 of the 24,192 Tsukihime animations use -32766.

## Easing and interpolation

- `[code]` The easing number comes from field 1 of the nearest earlier key whose field 1 is set. The numbers are listed in [easing curves](../engine/easing.md).
- `[data]` Field 2 in Tsukihime keys: 0 in 26,436 keys, 1 in 72 keys and 2 in 11,781 keys.
- `[knife]` Mode 1 runs a natural cubic spline through the field's values across the whole animation. Mode 2 holds the earlier value. Mode 0 is linear.
- `[knife]` Fields 15 and 17 to 27 never blend. They hold their value from one key until the next.
- `[knife]` Tsukihime id 9999 is eased as a whole. Its clock uses the easing of its first key. No other Tsukihime id has this flag.

## Timing and loops

Each animation has a duration `D` from the duration table, and a loop point `L` from its loop table or function. `t` is the animation's time.

- `[knife]` With no loop point, the animation ends when `t` reaches `D`.
- `[knife]` With a loop point, if `L` is 1 or less, or `L` is at least `D`, `t` wraps modulo `D`. Otherwise `t` wraps into the range from `L` to `D`.
- `[code]` Times and durations are in milliseconds. The Switch evaluator counts 60 Hz ticks and multiplies by 50 / 3 (T `0x952a8`), which is 16.67 ms a tick. So a duration of 20,000 is 20 seconds. Knife reads them as milliseconds too `[knife]`.

## From an id to its keyframes

For id `n` (from 1):

- The keys run from `end(n - 1)` up to `end(n)` minus 1, where `end(0)` is 0. So id 1 starts at key 0.
- Its duration is the duration table entry `n - 1`.
- Its field mask is entry `n`.
- Its loop point comes from its loop table or function.

`[code]` `[data]` Worked example, Tsukihime id 344:

- `end(343)` is 761 and `end(344)` is 763, so the keys are 761 and 762.
- The duration is 20,000.
- Key 761 is at time 0. It has easing 3, x 895, y 346, zoom 1500 by 1500 and priority 518.
- Key 762 is at time 20,000. It sets only y, to 308.
- `[knife]` y moves from 346 to 308 over the duration, eased by easing 3. x stays at 895, because key 762 does not set it.

## Differences

- `[data]` Mahoyo Switch and Mahoyo Steam have the same counts and the same record size. 28,105 of 28,141 keyframes are identical byte for byte. The bytes that differ are at offsets 0, 1, 8, 10, 12, 13, 16, 24 and 58: time, x, y, opacity, pivot y, zoom x and grain.
- `[data]` Durations match for 8,363 of 8,372 ids. The ids that differ are 7442, 7443, 7455, 7456, 7612, 7613, 7615, 7616 and 8359.
- `[data]` Field masks match for 8,372 of 8,373 ids. The id that differs is 6091.
- `[code]` The Steam easing walk checks only field 1 for a sentinel. The Switch walk also skips keys whose field is -32766, as above (S `0x1400a4149`).
- `[code]` Steam forces hold on fields 15, 17 to 21 and 24 to 26, using a bitmap (S `0x1400a427f`). `[knife]` Switch forces hold on fields 15 and 17 to 27. So on Steam, fields 22, 23 and 27 follow the key's own mode.
- `[code]` The Steam easing-flag accessor returns true for a set of ids, not one. It includes ids 3096 to 3101, 3120, 3121, 3185 to 3188, 3469, 4342 and 4343 (S `0x1400a43f0`). Tsukihime's flag is id 9999 only.
- `[data]` The same id is a different motion in each game. Mahoyo Switch id 344 uses frames 1055 and 1056, duration 8,000, x from 277 to 217, y from 133 to 103, and zoom from 100 by 200 to 260 by 360. Mahoyo Steam has the same ends and duration for id 344, so the two Mahoyo builds agree there. Tsukihime id 344 is the motion above.
- Start-time handler differences, such as opacity and window policy, are on the [STMA](../engine/opcodes/STMA.md) page.

## Open questions

- [inferred] The meaning of pivot, clip and scale-factor fields 6, 7, 11 to 14, 24 and 25: units and effect are not checked.
- [data] Negative zoom values occur, for example -527 in 1,649 keys. Their effect is not checked.
- [data] Rotation values beyond one turn occur, down to -323000. It is not known whether the engine wraps them.
- [inferred] Which native screens use which animation ids.
- [inferred] The full set of ids in the Steam easing-flag accessor is not enumerated here.
