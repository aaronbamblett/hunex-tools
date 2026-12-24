# FCLN

Starts a focus-line overlay: thin rays drawn over the scene. On the Switch build, operand 5 picks the overlay type, and a script stops the overlay with `_FCSP()`. The Tsukihime Switch scripts use it 26 times. Stock Steam has no type choice: opcode `0x3a0` always plays one fixed overlay, so a script that needs a particular type will not work in an unmodified game.

Source spelling: `_FCLN(600,200,,,32,4)`.

## Operands

| Position | Meaning | Values | Default |
|---|---|---|---|
| 0 to 4 | Never read, on Switch or Steam | any | not used |
| 5 | Overlay type on Switch | 4 to 33: a typed overlay, 30 types. 1 to 3: a separate branch, see Switch build. 0: stops a running overlay. Above 33 or negative: nothing happens. | 0 |

Example: `_FCLN(600,200,,,32,4);` (scene 173, statement 1264) starts type 4. The position operands are ignored.

## Using it

- The statement returns at once. It installs no wait and plays no audio. [code]
- Leaving out operand 5 stops a running overlay, because the default type 0 is the stop path. [code]
- A type above 33 or negative does nothing, and the running overlay carries on. [code]
- Starting the type that is already running, while it is fully on, changes nothing. [code]
- A scene that ends (`END_`, `RTM_` or `RDED`) also turns the overlay off. [knife]
- A save made while the overlay is on restarts it when the save loads. [knife]
- The text pass draws the overlay only while variable F963 is not 1. [knife]
- On Steam the type is ignored, and the same fixed overlay plays for every type. [code]
- The Mahoyo build ignores operand 5 and always plays type 4 (see Mahoyo Switch). [code]

## Switch build

### Overlay start

[code] The handler at T `0x8f610` reads only operand 5 (default 0). It saves the type at byte `+0x19a9` and calls T `0x83bc0(type,0)`. It returns zero. It does not wait and plays no audio.

[code] Startup order: T `0x8f638` calls `0x5ecd0`, then T `0x8f674` calls `0x83bc0`. The overlay starts before the STCH and STMA statements that follow it in the same scene. The handler does not wait for their image requests.

[code] In `0x83bc0`, type 0 with a zero fade goes to the stop path at T `0x83d08`. Types 4 to 33 start a typed overlay, and a type already running at full strength returns at once (T `0x83c08`). Types 1 to 3 go to a jump table at T `0x83cdc`. Other values return at T `0x83c9c`.

### Pools and per-type parameters

[code] Each of types 4 to 33 uses a 400-entry pool. The count table at T `0x236ffc` holds 12 bytes per type, and each type 4 to 33 has count 400. Pool entries start at T `0x13583f4` with stride `0x38`.

[code] The initializer T `0x83990` reads per-type parameters from a 30-row table at T `0x235f1c` (stride `0x90`).

[code] Pool fields used by the draw: an s16 key at `+0` (an entry is live when the key is zero or more), an i16 angle at `+0xa`, an f32 position at `+0x18` (x) and `+0x1c` (y), an f32 alpha at `+0x20` (live only above zero), and an arm pair (sx, sy) at `+0x30` and `+0x34`.

### Count and spawning

[code] T `0x840cc-0x8410c` picks a random count, caps it at 400, and halves it for types 4 to 8. The clear loop at T `0x84158-0x84190` stores `0xffff` to each entry from the generated count up to entry 399. A key of `0xffff` is negative as an s16, so those entries are not live.

[code] Keyframe selection lerps alpha between the two keyframe times that bracket the current time. Past the last valid keyframe, the selector re-lerps bracket 0 (T `0x84024`). That path needs four valid keyframe times, and no shipped row has them. [knife] Knife also gives each effect up to four timed keyframes.

[code] The spawn-delay gate uses the clock at pool `+0x3a` and resets on each spawn (T `0x84094-0x840c8`). The first spawn waits for the keyframe's spawn delay, which is 80 ms for type 6.

[data] Held rays re-randomise every frame (spawn gate 32 ms), seen in a Switch capture of type 4.

### Types 1 to 3

[code] A per-frame integration and max-distance expiry (T `0x84524-0x845d0`) serve only types 1 to 3, reached through the out-of-range path at T `0x83f48`. Types 4 to 33 move in the draw, not in the tick. [knife] Knife reads types 1 to 3 as falling musical-note sprites with their own drift. See Unverified.

### Draw (T `0x84730`, count 400)

[code] The draw takes the overlay level as its first argument (`fmov s8,s0` at T `0x84760`). Alpha is multiplied by the level (T `0x84a38`), clamped at zero, multiplied by 255 and truncated to a byte in the vertex (T `0xaed10`).

[code] Angle: θ = i16 × π / 32768 (T `0x84a64-0x84ad8`).

[code] Render size: the i32 pair at `[ctx+0x1390]` and `[ctx+0x1394]` (T `0x84c10`, `0x84c5c`). It divides the 640 × 448 canvas, so the screen corner is (W/640 × c.x, H/448 × c.y), where W and H are the render size.

[code] Corners, in 640 × 448 canvas units, with p = (pool `+0x18`, pool `+0x1c`):

- c0 = p
- c1 = p + (cosθ · 960 · sx, sinθ · 960 · sx)
- c2 = p + (−sinθ · 2 · sy, cosθ · 2 · sy)
- c3 = c1 + (−sinθ · 2 · sy, cosθ · 2 · sy)

[code] Each vertex is 36 bytes (T `0x84840`): x and y floats, a zero and 1.0 values, the alpha byte at `+0x18`, and texture coordinates at `+0x1c` and `+0x20`.

[code] Texture: the 1920 × 128 EFFECT_PARTS texture 3. Each type samples a 960 × 2 rect. Its origin comes from an 8-byte entry at T `0x2371a0`, indexed by type − 4. Only four types have a nonzero origin: type 6 (0, 10), type 7 (0, 40), type 10 (0, 30) and type 18 (850, 120). The other types use (0, 0). [data] Read from the Switch module.

[code] UVs: u = x / 1920 and v = y / 128. With rect origin (x, y): u0 = x/1920, u1 = (x+960)/1920, v0 = y/128, v1 = (y+2)/128. Vertices c0, c1, c2 and c3 take (u0,v0), (u1,v0), (u0,v1) and (u1,v1), drawn as triangles (0,1,2) and (1,2,3).

### Ray placement (initializer T `0x83990`)

[code] Pool position: p = (param + 0.7 × random radius × (cosθ, sinθ)) × (640/1280, 448/720). The pool therefore holds canvas units. [inferred] Switch rays are radial from the keyframe centre.

### Timing [data] from a Switch capture of type 4

- The first lines appear 0.067 s after the input response.
- The zoom, brighten and dim sequence lasts about 0.5 s.
- The outgoing level starts at the FADS command (T `0x4c670`, update T `0x4a178`). The outgoing image is gone about 0.933 s later.
- The stop fade drops the alpha by about 0.033 per 30 fps frame.

### Mahoyo Switch

[code] The Mahoyo Switch handler (W `0x6e8d0`) reads no operands. It stores type 4 at `+0x185d` and calls W `0x65960(4,0)`, a helper that the Mahoyo FLNT, FLOP and FLSP handlers also use. [code] `0x65960` returns at once for any type above 4, so only type 4 has an overlay. [knife] Knife gives that overlay 20 lines and reads effects above 4 as doing nothing.

[code] The Mahoyo FCSP handler (W `0x6e940`) reads no operand and stops the overlay over 24 frames, with no duration. See the FCSP page.

## Steam build

[code] Opcode `0x3a0`. Handler S `0x140106610` consumes five operands without reading them. It schedules one fixed focus-line overlay and returns zero. Recipe id: H `_FCLN:source`.

[code] The initializer S `0x140151320` reads a table at `0x140580530`. The per-tick update is S `0x140151490`, which returns early when task `+0x10` is zero or owner `+0x218` is nonzero. Teardown is S `0x1401511b0`.

[data] The stock asset `FocusLine.mzp` is a 960 × 2 strip with grey RGB (mean about 175). It is the stock overlay texture.

## Differences

[code] Switch picks an overlay type and its pool. Steam has no type selection: one fixed overlay plays for every type (S `0x140106610`; Switch T `0x236ffc`).

[code] Particle count: Switch uses up to 400 records per typed pool. The Steam native vector holds 20 records.

[code] Switch selects a row of the strip for each type through the rect origins at T `0x2371a0`. The Steam native setup attaches the whole 960 × 2 strip with no crop (S `0x140151a19`).

## Unverified

- Steam onset and fade timing are not measured on the stock build.
- Type 9 onset and stop are not compared. Types other than 4 and 9 are not checked against Switch, except where noted in the Switch notes.
- The Switch sampler's min and mag filters are not established. The NVN header is not on disk, so the enum names are not verified.
- The Switch arm pair (sx, sy) for each type is not traced to its source table. Steam has no proven match for the per-type geometry or density.
- Layer: whether the rays sit under the character sprite on Steam is not established. Switch frames suggest they do.
- [knife] Knife names the overlay texture as `EFFECT_PARTS` texture 24. Our reading of the same asset is texture 3, the 1920 × 128 texture named `FocusLine`. The two use different numbering, and our reading comes from the file contents, so we keep texture 3. Knife's index has not been checked against the asset.
- [knife] Knife reads types 1 to 3 as falling musical notes (`FallNote0` to `FallNote2`, textures 21 to 23, 50 sprites). Our trace has only the tick-side motion at T `0x84524` and the branch at T `0x83cdc`. The notes reading has not been traced.
