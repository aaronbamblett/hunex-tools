# RTST

`_RTST` records that the player has entered a flowchart node in this session. It sets a session bit for the index and, on some scenes, also sets the current node. Nothing on screen changes. The stock Steam build has no equivalent handler, so a Steam script cannot reproduce the session gate.

Source spelling: `_RTST(486)`.

## Operands

| Position | Meaning | Allowed values and default |
|---|---|---|
| 0 | Index of the flowchart node | 0 to 575. A missing or invalid value does nothing. [code] |

## Using it

- [code] `_RTST` does not draw, play sound or wait. It sets bits and carries on.
- [code] The session bit is what `_RDED` checks before it marks a completion. Without `_RTST` for that index in the session, `_RDED` does nothing.
- [knife] Knife describes `_RTST` as entering the flowchart node in this playthrough. Its `_RDED` completes a node only when that node is the current one and was entered this way.
- [code] On Switch, `_RTST` sets the current node only for indices 533 to 557, or when the flag F24 is nonzero (the scene is being replayed).
- [data] 527 uses in the corpus, 122 of them early. Example: `dump/scr0001.txt:1`, statement 11, `_RTST(486);`. It follows `_RDST` with the same index and precedes effect clearing, `_ATSV` and `_RDAS`.

## Switch build

T addresses are offsets in the Switch module `main.bin`.

[code] The dispatcher at T `0x77bb0` calls the handler at T `0x8fc30`, then resumes ordinary dispatch at `0x77bb4`. The handler checks that operand 0 is present and is at most `0x23f` (575). For a valid index it ORs `1 << (index & 7)` into the session bank, which is a set of halfwords in the script-variable array at F201 plus `(index >> 3)` (`0x8fc50` to `0x8fc90`). The base is T `0x1251b5a`, read from the pointer at T `0x351300`. This bank is separate from the persistent bank that `_RDST` writes and the completion word that `_RDED` uses.

[code] After the session write, the handler stores the index into F110 (local `+0xdc`) when the index is 533 to 557 (`0x8fc94` to `0x8fca0`). F110 is the current flowchart node. It also does so when F24 (local `+0x30`) is nonzero (`0x8fca4` to `0x8fcac`). F24 is the replay guard.

[inferred] `_RDED` reads the current node and the session bit (T `0x8f958` to `0x8f978`). Other readers include `0x8f830`, `0x13498`, `0x14d44` and `0x80170`. The handler has no drawing, audio or wait task.

## Steam build

S addresses are virtual addresses in the Steam `WoH.exe`.

[inferred] The stock build has no direct session or current-node handler. The primitives traced for this are VM variable access at S `0x14007bed0` and `0x14007dc00`, and persistent bit read and write at `0x14007db00` and `0x14007e5e0`. Native read-bit opcode `0x128` (S `0x140109910`) sets a bit immediately, without the current-node rules.

[data] Mahoyo has 205 `0x128` calls, for example `raw/1_0.chs@0x7bdc` with operand 0. These show the native marking primitive, not Tsukihime's session bank. No stock RTST recipe was identified.

## Differences

[inferred] The Switch session bank is local to the session. On Steam there is no matching bank, so a `_RTST` gate cannot be reproduced with the stock opcodes.

[inferred] Whether native consumers of the local session words are complete is not established.

## Usage

[data] 527 uses in total, 122 of them early. See Using it for the example. This is an entry marker, not a completion operation.

## Mahoyo Switch

- [knife] Knife reports that its Witch on the Holy Night build does not implement `_RTST`.
- [inferred] The October dispatch scan lists no Witch dispatch for this command. That scan was not re-run here.

## Unverified

- [inferred] Indices 532 and 558, and the gap at 557 (`dump/scr0519.txt`), have not been checked on Switch.
- [inferred] Load, replay, and `_RTST` with F24 nonzero have not been checked.
