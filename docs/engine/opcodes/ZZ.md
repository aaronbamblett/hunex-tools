# ZZ

ZZ is a script marker. It shows no text, adds no wait and plays no sound. A named ZZ defines a label that other statements can jump to. Every ZZ also sets a read and skip history position, which the message read and skip logic uses. The history position is not kept at run time on Steam.

ZZ is not an engine command on either build. On Steam the compiler turns a named ZZ into a compiled offset and drops the history position. See Steam build.

Source spelling: `_ZZ00b01(START)`.

## Operands

| Position | Meaning | Values |
|---|---|---|
| 0 | Suffix: a history group and a sequence. The first three hex digits are the group and the last two the sequence. | Five hex digits, for example `00b01` gives group `0x00b` and sequence `0x01`. |
| 1 | Optional label name. A named label is a branch target for other statements. | A symbol such as `START`, or empty. An empty label still sets the history position. |

## Using it

Example: `_ZZ00b01(START);` sets a history position and names the label `START`. Other statements can branch to `START`.

- A named label works as a branch target on both builds [code] (Switch local branches through `0x592c0`; Steam offset branches at S `0x14007cad0`).
- A label is defined only when the name is not empty [knife]. An empty `_ZZ00b01();` still sets the history position [code] (T `0x77c10–0x77cb0`).
- On Steam, a branch to a ZZ label moves the instruction pointer at once and does not rebuild the Switch history state [code] (S `0x14007cad0`, `0x14007cb00`).

## Switch build

[code] `ZZ` with five hex digits and an optional label is a label and history marker, not a dialogue statement. The shared Z handling decodes a three-digit hex group and a two-digit hex sequence, stores the current and remembered group and sequence, and checks the per-group history and skip data (T `0x77c10–0x77cb0`, `0x77ccc–0x77cf0`).

[code] At T `0x7849c–0x784ac` only M reaches display and Y takes its label path; any other letter, Z included, continues at `0x76730`. Passing through ZZ therefore adds no dialogue wait, click wait or direct audio. Local branches resolve named targets through `0x592c0` (`0x7c304–0x7c310`).

## Steam build

[code] The hunex-chs compiler canonicalizes all-hex ZZ suffixes (`src/source.rs`). Its label recipes accept an empty form or a symbol and emit no command body. A named label defines a compiled offset. The prologue emits name comparisons through opcode `0xf7` and conditional jumps for scene entry (`compile::lower_special`). There is no one-to-one runtime ZZ opcode, so the Steam build has no stock ZZ instruction.

[code] The Steam offset branches at S `0x14007cad0` and `0x14007cb00` change the instruction pointer at once. They do not rebuild the history state.

[data] Mahoyo's 250 raw Steam CHS files contain 1,071 conditional jumps and 198 unconditional jumps. These include compiler-generated labels and macros, so they do not give a count of ZZ markers. `raw/1_0.chs@0x4c–0x60` compares START through the entry dispatch.

## Differences

[code] A named label and the suffix history are independent. Keeping a label reachable does not keep the shared Z state writes (T `0x77c98–0x77cb0`; `src/source.rs`).

[inferred] Save, read and skip behaviour at an empty ZZ or at a branch entry may differ from Switch, without any missing visible text.

## Usage

[data] 2,570 lexical occurrences in the Tsukihime script corpus, of which 439 are early (`dump/scr*.txt:1`). Example: `dump/scr0000.txt:1`, statement 1, `_ZZ00b01(START);`, after an empty ZZ marker and before the F823 initialization. The suffix group is 0x00b and the sequence 0x01; START is the entry label.

## Unverified

[inferred] Whether a Steam scene entered at a named ZZ label keeps the Switch read, skip and save history is not established.
