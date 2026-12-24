# ZM

ZM shows one line of dialogue or narration and records that the line has been read. The text types out in the message window, then the line waits for a click, or moves on in auto or skip mode. Scripts use it for nearly every spoken or narrated line.

On Steam, ZM compiles to message opcode `0x140`, which the stock build also uses for MSAD. The Switch read history described below is not kept on Steam; see Steam build.

Source spelling: `_ZM<suffix>($<text-id>)`, for example `_ZM01801($000107)`.

## Operands

| Position | Meaning | Values |
|---|---|---|
| 0 | Suffix: a history group and sequence, five hex digits. The group is the first three and the sequence the last two. | The usage example below gives group `0x018` and sequence `0x01`. Switch decodes five fixed positions with digit and lowercase hex arithmetic [code]; uppercase is not shown to behave the same. The Steam compiler accepts any nonempty all-hex suffix [code]. |
| 1 | Text ID: a decimal token of the form `$NNNNNN`, optionally followed by `^` and then `@n`. | `^` makes a line break in the text. `@n` sets the Steam message mode to 1 [code] (see Steam build). |

## Using it

Example: `_ZM01801($000107);` shows text `$000107` and records group `0x018`, sequence `0x01`.

- On Switch a message marked unread does not let skip pass it. Skip stops at the first unread line [code] (T `0x5db90`, `0x78428–0x7843c`).
- The Switch read test is: a line is read when its sequence is at or below the stored high-water mark for its group [code] (T `0x77cbc–0x77cf0`).
- On Steam, a line's read state comes from Steam's per-instruction bit, not from the suffix [code] (S `0x1400e7f27–0x1400e7f72`). Read-only skip is expected to work natively for compiled scenes [inferred].
- Equal text does not mean equal history. Two lines with the same text can have different suffixes [code] (T `0x77c10–0x77cb0`).
- A compiled scene that reuses a Mahoyo entry name inherits Mahoyo's read bits, so old bits can mark new text as read [data]. Give new scenes new entry names.

## Switch build

[code] The message form `ZM<hex-group><hex-sequence>(text)` enters the shared Z bookkeeping path. The five suffix characters decode to a three-digit hex group and a two-digit hex sequence, stored in current and remembered fields (T `0x77c10–0x77cb0`). The associated read and skip checks test group `0xfb3` or below and the per-group byte at `+0xd` (T `0x77ccc–0x77cf0`). This suffix is separate from the decimal text ID.

[code] Only M enters display. T `0x7849c–0x784ac` branches to `0x7c380`, which calls the message routine `0x6db80` with the payload and yields. The routine updates message and window state, parses the text (T `0x6dccc–0x6dd8c`), and consumes any staged voice (T `0x6e804–0x6e87c`). Text can therefore display and trigger a voice clip.

[inferred] Click, auto and skip state decide when the message releases. No fixed wait or unconditional click requirement is established from the entry slice (T `0x6db80`; shared read and skip guards `0x77cb4–0x784ac`).

### Commit timing

[code] The Z handler commits the identity held in the current fields to the per-group bank when the new sequence is higher than the stored value and the group is `0xfb3` or below (T `0x77318–0x77358`). It then decodes the new suffix into the current fields and tests it against the bank (T `0x77c10–0x77cb0`, `0x77cb4–0x77cf0`). A line's own identity is therefore committed when the next ZM, ZZ or ZY runs, not when it displays.

[code] The page-snapshot restore (T `0x5bd20`, `0x5be78`, `0x5be8c`, `0x5d4c8`, `0x5d514`) is the only other writer of the identity fields.

[code] Skip-only read check: the bank byte is read from the static blob at `[0x3513c0]` at base `+0xd` plus the group (T `0x77cbc–0x77cf0`). A line is read when its sequence is at or below the stored byte. The write at T `0x77318–0x77358` stores the high-water sequence per group. The scene banks used by RDST, RDED and RTST are separate and are not read here (T `0x77cd4`).

[inferred] The bank bytes at `+7` to `+0xb` of the same blob hold audio levels from the settings structure (T `0x2b8e0–0x2b8f4`, `0x2c4d0–0x2c4fc`). So the read bank appears to persist with the Config settings, not with a save slot. The serializer that writes it to disk was not found, so the storage location is not established.

## Steam build

[code] The source parser strips all-hex suffixes from ZM's canonical name and keeps the raw spelling (the H source parser). The compiler's `lower_message` (the H compiler) uses the payload, turns `^` into a newline, gives the line a new sequential message index, emits metadata `0x7b` with magic `0x12345678`, then pushes mode, 1, 0, 0 and the text, and calls `0x140`. The original suffix is not encoded in this lowering.

[code] The mode is 0 when a WKST with value 63 comes before WNTY, ZM or MSAD. It is 1 for `@n`. Otherwise it is WNTY plus 1 (the H compiler).

[code] The handler S `0x14010a170` parses and stages the text and starts a native task. An ordinary task is installed at VM `+0x24e8` and returns 1. The special immediate branch runs callbacks and returns 0 (S `0x14010a264–0x14010a2b9`, `0x14010aeee–0x14010aff7`). Message and input timing is native, and it does not follow the Switch suffix history.

[code] Steam tests a native read bitmap, one bit per code byte at the current VM byte offset (S `0x1400e7f27–0x1400e7f72`). Bits are set after each VM instruction (S `0x14007b910–0x14007b9a8`) and keyed by the script's archive entry name.

[data] Mahoyo has 23,139 calls to `0x140` in 250 raw files. Example: `raw/1_0.chs@0x738–0x760` pushes 1, 1, 0, 0 and a decimal text token. These calls may include MSAD calls, which share the opcode.

[data] Mahoyo's own `1_0.chs` body is 33,313 bytes. A save load keeps the overlapping prefix of the read bitmap (S `0x14005fda0`), so an entry name reused by a compiled scene carries old bits.

### Text speed

[code] The stock glyph-step code takes the Config text-speed slider value and forms `v = (slider × 255) >> 7` (S `0x14010ac07`). It then sets a factor `f`: 768 when `v` is 255 or more; `v / 200 + 0.0768` when `v` is 200 or less; and `(v − 200) × 0.0625 + 1.0768` otherwise (S `0x14010ac1d–0x14010ac4f`). The step is `1 / (f × 0.768 × 60 / 1000)`, so a higher slider gives a larger factor and a smaller step (S `0x14010ac66–0x14010ac8a`). The result fits milliseconds per character: at the default slider value of 64 it comes to 30.5 [inferred].

[code] Switch's Config defaults for the text speed are 34 (unread) and 15 (read), in the same units as the slider (see the CLO3 page).

## Differences

[code] Switch decodes five fixed suffix positions with hex arithmetic. The Steam compiler accepts any nonempty all-hex suffix, including uppercase and other lengths. Those spellings are not shown to behave the same on Switch (T `0x77c14–0x77c88`; the H source parser).

[code] A decimal text ID, the hex suffix and the compiler's message index are three separate identities (T `0x77c10–0x77cb0`; the H compiler).

[inferred] Message waits can differ through mode lookahead, rewriting of the C state (see the WKST page), and missing history and skip bookkeeping. Showing text does not prove that auto and skip work the same way.

## Usage

[data] 42,589 lexical occurrences in the Tsukihime script corpus, of which 9,259 are early in the script (`dump/scr*.txt:1`). Example: `dump/scr0001.txt:1`, statement 89 (one-based), `_ZM01801($000107);`, after WNTY and before the F823 reset. The suffix group is 0x018 and the sequence 0x01; the text ID is decimal 107.

## Unverified

[inferred] Steam skip after a title load, and a Steam read bitmap that matches the Switch history, are not established by the source.

[inferred] Where the Switch read bank is stored on disk, and whether a load restores the page the player saw.

