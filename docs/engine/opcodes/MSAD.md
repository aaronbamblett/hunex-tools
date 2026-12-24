# MSAD

MSAD continues the message already on the window. On Switch it adds the new text to the current message, and it consumes any voice staged by VPLY for that line. Scripts use it to add a second part to a message without starting a new one.

No stock Steam opcode is specific to MSAD. On Steam it compiles to the ordinary message opcode `0x140`, the same opcode as ordinary messages. Whether Steam keeps the earlier text on the window is not established; see Steam build.

Source spelling: `_MSAD($000120)`.

## Operands

One operand: the text reference, a decimal token of the form `$NNNNNN`. A table is not needed.

## Using it

Example: `_MSAD($000120);` adds text `$000120` to the message already on the window.

- On Switch, text appends to the existing buffer. The buffer holds at most 0x300 bytes, and a trailing `@k` is removed [code] (T `0x6e430`, `0x6e4e4–0x6e5b4`).
- [knife] MSAD ends the frame's dispatch, as WTTM does, and it waits for a click like any message unless the text ends with a control code. An empty MSAD appends nothing.
- On Switch, MSAD does not wait for the voice clip to end. VCWT is the explicit voice barrier [inferred] (T `0x770b0`).
- On Steam, MSAD is a new message item, not a continuation [code] (the hunex-chs compiler). Test the line on Steam before relying on it.

## Switch build

[code] A message continuation and display command, not an audio start or audio delay. Dispatch at T `0x79008–0x79018` selects `0x7c7b0`, which conditionally copies the saved message state and clears its `+0x7be` flag before it calls `0x6e430`. That routine appends the source text to the existing message buffer, removes a terminal `@k` when present, limits the buffer to 0x300 bytes, and processes inline controls (`0x6e4e4–0x6e5e8`). The operand is a text reference.

[data] Empty and control-only contents occur in the corpus (`dump/scr0001.txt:1`, `dump/scr*.txt:1`).

[code] The routine updates message rendering and state through `0xaa0d0`. It can consume the voice that VPLY staged for the line (T `0x6e804–0x6e87c`), start it at `0x6ea50`, and then clear the pending voice at `0x6e8a4`. The statement exits through `0x7d00c` after setting up the message (`0x7c80c–0x7c814`).

[inferred] Message progression depends on text, input and control state, not on the end of the voice clip.

### Mahoyo Switch

[code] Witch on the Holy Night dispatches MSAD by a compare at W `0x58e94`. A match branches to W `0x5ed08`, and other names go to the unknown-command path at W `0x57508`.

[data] The Mahoyo Switch script has 292 MSAD statements. The handler after the dispatch is not traced on this page.

## Steam build

[code] The compiler maps MSAD to message opcode `0x140`, with handler S `0x14010a170` (registration `0x1400e7725`). The same mapping serves ordinary messages. The mode is 0 when a later WKST `eq 63` appears before the next message or window boundary, and 1 for text containing `@n`. Otherwise the mode is WNTY plus 1 (the hunex-chs compiler's message recipe).

[code] The handler reads the text and numeric fields (S `0x14010a264–0x14010a2b9`), builds a native message state, and can attach its task at `[ctx+0x24e8]` (S `0x14010af59–0x14010af6a`). Voice-state merging is at S `0x14016bbde–0x14016bda3`.

[data] The Mahoyo raw corpus has 23,139 calls to opcode `0x140`. Example: `raw/1_0.chs@0x760` is mode 1 with numeric fields 1, 0, 0 and text reference `$000000`. The bytecode cannot separate MSAD calls from ZM calls, because both use this mapping.

## Differences

[code] Switch's continuation buffer is bounded to 0x300 bytes and strips a trailing `@k`. The Steam compiler's message lowering turns `^` into a newline and has no MSAD-specific append branch (T `0x6e4e4–0x6e5b4`; the hunex-chs compiler).

[inferred] Retained text, control-only messages, auto and skip progression, and voice replay may differ on Steam. A Steam script that waits for a text-state flag could stall if the shared mode does not set that flag. This is not demonstrated by reading the code.

## Usage

[data] 678 lexical occurrences across the Tsukihime script corpus, of which 97 are early. Forty-five calls have empty contents, and sixteen contain only `@k@e`. Example: `dump/scr0001.txt:1`, statement 321, `_MSAD($000120);`, after a ZM message that ends in a newline.

## Unverified

[inferred] Whether Steam keeps the earlier text when MSAD follows ZM, and whether a control-only MSAD starts its pending voice once, are not established. Until they are, a Steam script should not depend on MSAD keeping the earlier text.
