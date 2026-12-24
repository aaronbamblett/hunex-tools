# JUMP

JUMP changes the scene. It loads another scene and starts it, optionally at a named entry label. Scripts use it for route changes, scene transfers and returns to a fixed scene. It shows nothing by itself; what the player sees comes from the scene that loads.

The Steam build has the transfer opcodes `0xF6` and `0xF3`, and the target must be a scene name, not a number. The Steam compiler needs a caller-supplied map from scene numbers to scene names. An unknown number is a compile error, so a Steam script cannot use a number the map does not list.

Source spelling: `_JUMP(240,START)`.

## Operands

| Position | Meaning | Values |
|---|---|---|
| 0 | Scene number: a 16-bit ID. | Matched against the scene-number table of 549 entries on Switch. The corpus uses 545 distinct IDs, from 240 to 8017 [data]. |
| 1 | Entry label (optional). | A symbolic label defined in the target scene, for example `START`. Without it, the scene starts at its default entry (entry value 0 on Steam). |

## Using it

Example: `_JUMP(240,START);` loads scene 240 and starts it at the label `START`.

- The jump is a scene transfer, not a branch within the script [code] (T `0x77dcc`).
- The entry label must be defined in the target scene. The corpus defines every one of its 629 entry labels exactly once in the mapped target script [data].
- On Switch the jump yields while a transfer byte is pending, and a mode word at `[0x351a28]` suppresses it [code] (T `0x76e24–0x76e30`, `0x77bbc–0x77bcc`).
- [knife] A number that is not in the scene table ends the script. The Switch engine's response to that case is not checked here.
- On Steam a scene is a named script, so the map from the number to the name must be supplied [code] (the hunex-chs compiler). Unknown numeric IDs are compile errors [code] (the hunex-chs compiler).
- Loading a target by name does not prove that the target reproduces all the Switch state. Missing entries, special modes and teardown or audio lifecycle need checking [inferred].

## Switch build

[code] `scene_number[,entry_label]` transfers scenes. The first-letter J dispatch goes straight to T `0x76e24`. Operand 0 is matched as an unsigned 16-bit ID against the 549-entry scene-number table at `0x235744` (`0x76e3c–0x76e80`). A pending byte at `[0x3519d8]` yields before the transfer, and the mode at `[0x351a28]` suppresses it (`0x76e24–0x76e30`, `0x77bbc–0x77bcc`).

[code] The following scan counts and parses the optional entry operand (`0x77dcc–0x77e84`). This is a scene transfer, not a branch within the script. It reads the scene mapping and the engine execution state, and it changes the scene and entry state. No separate sound or image operation is identified at dispatch. The scene lifecycle decides what follows (T `0x76e24`, `0x77dcc`).

### Mahoyo Switch

[code] Witch on the Holy Night reaches JUMP through a jump-table entry at W `0x575f8`. Its handler has not been checked on this page.

## Steam build

[code] The compiler requires a caller-supplied scene-name mapping. It emits the entry value (default 0), the setup `0xF6`, the scene-name string, and the transfer `0xF3` (the hunex-chs compiler, `src/compile.rs`). `0xF6` is handled at S `0x14007dde0`, and `0xF3` reaches S `0x14007c440` through `0x14007ddc0`. The transfer loads the scene data and returns a scheduler status; its failure paths report errors (S `0x14007c6eb–0x14007c7a1`).

[code] The entry label is dispatched by the generated code: `0xF7` (S `0x14007de70`) followed by `0x19`, which jumps to the matching label. If the stored pointer is NULL, the default entry runs (the hunex-chs compiler, `src/compile.rs`).

[code] Steam works with the entry and the scene name, not with Switch's numeric registry ID. The transfer is lifecycle work, not a timer or a predicate wait. Name mapping does not by itself reproduce every Switch mode guard.

[data] Mahoyo's 250 raw files contain 576 calls each to `0xF6` and `0xF3`. Example: `raw/1_0.chs@0x7d5c–0x7d70` sets entry 0 and transfers to scene `1_1`.

## Differences

[code] Switch uses a 16-bit numeric scene lookup. Steam opens named CHS scenes and resolves the entry through the generated dispatch (T `0x76e50`; `src/compile.rs`).

[inferred] A scene that Steam resolves by name may still differ from Switch in its inherited flags, music or teardown.

## Usage

[data] 1,741 lexical occurrences in the Tsukihime script corpus, of which 160 are early (`dump/scr*.txt:1`). 1,112 have one operand and 629 have an entry label. The corpus has 545 distinct scene IDs and 539 distinct (scene, entry) pairs. All scene IDs are keys in the 549-entry map, and every entry label is defined once in its target script. No entry operand is numeric, and no two targets share a label.

[data] Example: `dump/scr0000.txt:1`, statement 68, `_JUMP(240,START);`, after the route-flag setup and at the end of the script. Other calls give a label or omit the entry.

## Unverified

[inferred] On Steam, the inherited flags, music and teardown of a scene entered at a non-default label are not established beyond name resolution.
