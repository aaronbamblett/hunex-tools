# SPRD

Loads the image pieces of one named image for a sprite slot ahead of time, so that a later draw in that slot can use them. It shows nothing and does not wait. Steam opcode `0x220` is a stock WoH.exe opcode [code].

Source spelling: `_SPRD(31,img0082,0,0,2,2)`.

## Operands

| Operand | Switch build | Steam build |
|---|---|---|
| 0: slot | Sprite slot. Default -1 [code]. | Sprite slot. Slots 0 to 63 are accepted. A higher value makes the handler return without a request [code]. |
| 1: name | Image name. Piece names are built from it and the cell coordinates [code]. | Image or symbol name, as the compiler accepts it [data]. |
| 2: x start | Start of the x span. Default 0 [code]. | Stored as the x start in the request, at `+0x208` [code]. |
| 3: y start | Start of the y span. Default 0 [code]. | Stored as the y start, at `+0x20c` [code]. |
| 4: x end | End of the x span. Default 0 [code]. | Stored as the x end, at `+0x210` [code]. |
| 5: y end | End of the y span. Default 0 [code]. | Stored as the y end, at `+0x214` [code]. |

The span is a rectangle of cells, from (x start, y start) to (x end, y end). The Steam handler reads operands 2 to 5 as given, with no sentinel check [code].

## Using it

Example: `_SPRD(31,img0082,0,0,2,2);` asks for the pieces of `img0082` to be prepared in slot 31, over the cells from (0,0) to (2,2). A later draw in slot 31 can then use them [inferred]. The corpus example is dump/scr0083.txt, statement 115.

Traps:

- [code] The command does not wait and plays no audio on either build.
- [code] On Switch, only the four corner cells of the span are visited. `0,0,2,2` prepares (0,0), (2,0), (0,2) and (2,2). A span that runs along one axis visits its two ends.
- [code] Stock Steam steps the x cell index by one up to the end bound (`0x140147770–0x14014777b`), so it visits every cell of the span. [inferred] The y axis works the same way, so a large span prepares many more pieces on Steam than on Switch.
- [inferred] Loading can hold a timed wait that starts just after the request. Put the request where the player is reading, not directly before a timed wait.
- [data] Corpus: 36 occurrences, 5 of them in dump/scr0001 to dump/scr0123.

## Switch build

[code] Dispatch at T `0x7750c` to `0x77578` reads the name through `0x56800`, reads operands 2 to 5 as integers (defaults 0), and reads the slot (default -1). It walks the start and end of each axis, stepping by `max(end-start,1)` (`0x79dd0–0x79f58`), so only the corner cells are visited. It builds the piece names (`0x79f58–0x7a048`), resolves them through `0x56d40` and `0x33600`, and allocates records in the 30-entry arrays at `0x1355058`. Dispatch then continues with no script wait and no audio call.

## Steam build

[code] Opcode `0x220` maps to S `0x1400ff920`. The handler pops the slot, the name and the four span values, in that order. It returns zero, so the script goes on (`0x1400ffc21`). A slot above 63 makes it return without a request (`0x1400ff9b8`).

[code] The request is written into the slot's preparation record. The dirty flag at `+0x1c8` is set, the name is copied to `+0x1d0`, the span is stored at `+0x208` to `+0x214`, and the request kind at `+0x218` is set to 1 (`0x1400ffb39`, `0x1400ffbe2–0x1400ffc09`).

[code] The request also copies six 32-bit values, four to `+0x1f0` and two to `+0x200`. Each value is the slot record's own value at `+0x48` to `+0x5c` unless it is the sentinel (0x80000000 for the first three, -1 for the last three). In that case the value comes from the slot's other record at `+0x40` to `+0x54` (`0x1400ffa91–0x1400ffaf2`). [inferred] The six are the slot's colour grade preset, brightness, contrast and RGB values.

[code] Which block is copied depends on the script object and its context (`0x1400ffb01–0x1400ffb2e`). If any of the object's first three words is nonzero, that block is copied. Otherwise, if the context's word at `+0x18` is nonzero and one of its words at `+0x1c` to `+0x24` is nonzero, the context block at `+0x1c` is copied. Otherwise the six values are copied.

## Differences

[code] Switch keeps the prepared pieces in one shared 30-entry pool. Steam keeps one request per slot.

[inferred] Switch visits corner cells only, while stock Steam visits every cell (see Traps). A script that relies on a span therefore loads different pieces on each build.

[inferred] Piece naming, resource limits and default state may differ between the builds even when a script compiles on both.

## Unverified

[inferred] Piece naming and resource readiness in the shared loader at S `0x14014767f–0x14014777b`, which STMA also uses, are not traced beyond the cell walk. How long a piece stays loaded is not settled.

[inferred] The meaning of the object and context blocks that can replace the six values is not traced.
