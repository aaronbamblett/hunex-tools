# FADE

FADE turns a full-screen colour-channel shift on and off. On Switch the picture is drawn as several copies, each shifted along a vector whose angle swings over time, and the message window stays sharp above them. A Switch capture of scr0001 shows horizontal bands about 300 to 600 px apart at 1920 wide [data]. The effect ramps in and out over about one second. WoH.exe has no stock opcode for it: the hunex-chs compiler has no FADE recipe [code], so an unmodified WoH.exe has nothing to run for this call. `FADS` is a scene transition and is not a stand-in.

Source spelling: `_FADE(40,)`.

## Operands

| Position | Meaning | Unit or values | Default |
|---|---|---|---|
| 0 | Type | 40 turns the effect on; 41 turns it off [code] | none |
| 1 | Offset | signed value, stored as the operand plus 127 [code] | 0 |
| 2 | Preset | stored as given; selects the look. Preset 16 is the one the corpus uses [data] | 0 |

Other types are handled by other cases in the Switch dispatch table, which this page does not describe. The corpus uses only 40 and 41 [data].

## Using it

Examples: `_FADE(40,);` turns the effect on with the defaults. `_FADE(40,-90,16);` turns it on with offset -90 and preset 16. `_FADE(41,);` turns it off.

Traps:

- [code] The call does not wait. The effect ramps in or out while the script goes on.
- [code] The ramp moves by 1/60 of full intensity per update, so a fade takes about 60 updates. A turn-on with an offset other than 0 skips the ramp and appears at full intensity at once.
- [code] On WoH.exe there is no stock opcode to run, so a script that uses FADE needs a modified executable that adds one.
- [knife] Turning the effect on while it is already on changes only its brightness and preset.

## Switch build

[code] The call at T `0x78f68` reaches the handler at T `0x5edb0`. The handler reads the type and dispatches it through a 42-entry byte table at T `0x235548`: each entry `b` selects the case at T `0x5eed4` plus four times `b`. Type 40 selects T `0x5f088` and type 41 selects T `0x5f0c0`. Other types go to their own cases or to the shared exit at T `0x5f218`.

[code] Type 40 (T `0x5f088`) saves the previous mode from the halfword at context `+0x898`, sets it to 4, and stores the offset plus 127 at `+0x8c0`. An absent offset stores 127, which is an offset of 0 (T `0x5f130`). It stores the preset at `+0x8c2`, with 0 when absent (T `0x5f1a8` to `0x5f1b0`). It then calls T `0x2f5f0` with mode 4, passing 1 when the saved mode was 0 (T `0x5f1ac` to `0x5f1bc`). The handler returns zero and installs no wait (T `0x5f218`).

[code] Type 41 (T `0x5f0c0`) clears the halfword at `+0x898` and calls T `0x2f640` with 5, then takes the shared exit.

[code] The global mode is at T `0x9e530c` and the intensity at T `0x9e5310`. Each update (T `0x30a30`) adds 1/60 to the intensity in mode 4 (T `0x30a40` to `0x30a7c`). In mode 5 it subtracts 1/60, and when the intensity reaches zero or below the mode is cleared to 0 (T `0x30a8c` to `0x30ab0`).

[code] The turn-on routine at T `0x2f5f0` stores the mode. For mode 4 it reads the offset at `+0x8c0`, and an offset other than 127 (an offset of 0) sets the intensity to 1 at once (T `0x2f618` to `0x2f62c`). A turn-on with a non-zero offset therefore appears at full strength, and a turn-on with offset 0 ramps from the current intensity.

[code] The draw entry at T `0x30dc0` copies the scene displaced along a vector. The amplitude is a float at T `0x9e5308`, scaled by an integer field at context `+0x1390` and divided by 960 (T `0x30f68`). The angle is a float at T `0x462ce4` in degrees, converted to radians by multiplying by 2π and dividing by 360 (T `0x30f94`). Each copy is shifted by the sine and cosine of that angle and of the angle plus π (T `0x30fa8` to `0x31000`). The result is a channel shift with a swinging angle.

[code] The copies are queued with the same blend tables that STBR uses (T `0x9f560` for the draw kind, T `0x9f530` for the shader index). Selector 8 is used with draw kind 7 and shader index 2, and selector 30 is used with draw kind 1 and shader index 0 (T `0x31054` to `0x311e4`). Shader indices 2 and 0 both resolve to a name beginning `shader/nexl_`, and the rest of the name was not read.

[code] Each copy's colour word is built as `0xff000000` plus the channel value shifted left by 16 bits (T `0x3104c`) or by 8 bits (T `0x310d0`), which is the channel split.

[knife] The same fields are script words F1100 (screen mode, the halfword at `+0x898`), F1120 (offset plus 127, at `+0x8c0`) and F1121 (preset, at `+0x8c2`). Presets 6, 7 and 12 use amplitude 2.5, preset 8 uses 3.5, preset 13 uses 1.5, and presets 9, 10 and the default use 3.1 with different swing amounts. Preset 16 is a brightness ramp: the brightness climbs from the offset towards 0 at 90/8 per second. A non-zero offset shows the effect at once.

[data] A Switch capture of scr0001 shows horizontal bands about 300 to 600 px apart at 1920 wide, with the message window drawn above them.

[inferred] The parts of the draw entry read here have no per-row term, so they do not explain the horizontal bands. The step that produces the bands was not found.

### Mahoyo Switch

[code] The Witch build (Mahoyo's Switch version) dispatches `FADE` at W `0x57744`, which branches to W `0x59240`, and that block calls `0x3faf0` at W `0x59244`.

## Steam build

[code] hunex-chs has no FADE recipe, so no stock WoH.exe opcode is named for FADE. `FADS` is opcode `0x200` (H `_FADS:0`).

[knife] `FADS` is a crossfade or wipe to a new stage, not a persistent effect.

## Differences

[code] Switch applies the effect. The compiler has no counterpart for WoH.exe, so the effect is absent there unless a modified executable adds one.

[inferred] Replacing FADE with FADS would change the timing and the visual meaning of the scene.

## Usage

[data] 61 calls in all: 28 turn-on and 33 turn-off. 15 of them are in scr0001 to scr0123. These are static occurrences, not execution counts. The common neighbours are `STRT` before and `STGS` after (20 occurrences). Example: scr0001, statement 1332, `_FADE(40,);`, between `FADS` and `SEFD`.

## Unverified

[inferred] The angle at T `0x462ce4` is read here, but the code that updates it was not traced. Its swing speed and range are therefore open.

[inferred] The step that makes the horizontal bands on the Switch capture is not found (see Switch build).

[inferred] Pause and skip timing, title and new-game resets, and device resets have not been measured on either build.

[inferred] The exact blend used for each copy was not read.
