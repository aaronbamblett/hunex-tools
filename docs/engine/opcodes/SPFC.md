# SPFC

Prepares a named image, with a brightness and contrast setting and a tint, so that a later sprite draw can use it. It shows nothing by itself and does not wait. Steam opcode `0x222` is a stock WoH.exe opcode [code], but Steam does not apply the 30-entry limit or the duplicate check that Switch uses (see Differences).

Source spelling: `_SPFC(29,aki_a_30_01_n01,,,,,12,)`.

## Operands

| Operand | Switch build | Steam build |
|---|---|---|
| 0: slot | Never read [code]. | Stored as the slot [code]. |
| 1: name | Image name. A `_X_Y` suffix is added when operand 4 or 5 is nonzero [code]. | Image or symbol name [data]. |
| 2: brightness | Passed as `1 + op2/255`, the same multiplier SNX2 sets. Default 0 [code]. | Stored as given [code]. |
| 3: contrast | Passed as `1 + op3*0.01`, the same multiplier SNX3 sets. Default 0 [code]. | Stored as given [code]. |
| 4 and 5: variant digits | Build the `_X_Y` suffix, formatted `_%d_%d`. Not stored [code]. | Stored as given [code]. |
| 6 | Forwarded to resource setup and stored. Default 0 [code]. Meaning unknown. | Stored as given [code]. |
| 7: tint | `0xRRGGBB`. Default `0xFFFFFF` (white) when empty or absent [code]. | Red, green and blue bytes are stored. Alpha is not stored [code]. |
| 8 | Never read [code]. | Not used by the recipes, except that a symbol name's recipe needs it empty [data]. |

## Using it

Example: `_SPFC(29,aki_a_30_01_n01,,,,,12,);` prepares `aki_a_30_01_n01` for slot 29, with 12 in operand 6 and every other operand empty. Empty brightness and contrast mean the 0 default, and an empty tint means `0xFFFFFF` on Switch. The corpus example is dump/scr0202.txt, statement 1240.

Traps:

- [code] On Switch, a variant suffix with no registry row does nothing. The handler returns without changing any state.
- [code] On Switch, a request that repeats an entry's id and all four of its fields is dropped. A 31st request is dropped while all 30 entries are full.
- [code] On Steam, the queue has no 30-entry cap and no duplicate check. The two builds differ when a script sends many or repeated requests.
- [code] On Switch, operand 8 is never read.
- [data] On Steam, a ninth field is accepted only for a symbol name whose ninth field is empty.
- [data] 422 of the 487 corpus calls leave the tint empty or absent, so the Switch default applies to most of them.

## Switch build

[code] Dispatch at T `0x79308–0x79368` checks two global suppression words (`0x351620`, `0x3515d8`), reads operand 1 as a string (`0x56800`), then reads operand 4 (`0x2d58`, `0x2e10`). The handler reads only fields 1 to 7.

[code] If operand 4 or 5 is nonzero, the handler formats `_%d_%d` (`0x14fa50`) and appends it to the name (`0x14f850`). It then looks the result up in the 23,000-entry registry (`0x56d40`, `0x7a1f4–0x7a268`). A miss returns without changing state (`0x7a268`).

[code] Field 6 defaults to 0 (`0x7a274–0x7a28c`). Fields 2 and 3 default to 0 (`0x7a42c–0x7a47c`). Field 7 is read as a string (`0x2d90`, `0x7a488–0x7a498`). An empty value takes the default `0xffffff` (`0x7ac6c`). A non-empty value goes through the tint parser `0x14f900`.

[code] The record goes into the 30-entry array at `0x1355058`, and holds the id, field 6, field 2, field 3 and the tint. A request with an equal id and all four fields is suppressed (`0x7ac84–0x7acfc`). When all 30 entries are occupied, the request is dropped (`0x7ad00`).

[code] Resource setup (`0x7b3b0–0x7b404`) calls `0xb5600` with the index plus `0x167`, the id, 0, field 6, the tint OR'd with `0xff000000`, -1, `1 + field2/255` and `1 + field3*0.01`. Dispatch then continues at `0x7b408` without waiting or starting audio.

## Steam build

[code] Opcode `0x222` maps to S `0x140100230`. The handler pops eight values: the slot (operand 0), the name (operand 1), then operands 2 to 7. It builds a record in which operand 6, operand 2 and operand 3 sit in adjacent fields, followed by the three tint bytes (red from bits 16 to 23, green from 8 to 15, blue from 0 to 7, alpha not stored), then operands 4 and 5 (`0x140100269–0x1401004a8`).

[code] The record is appended to the script context's request list, at `+0x270` of `[script+0x2508]`. The list's dirty flag is at `+0x268` and its count at `+0x278` (`0x1401004ab–0x140100504`). The handler returns zero, so the script goes on.

[code] The consumer at S `0x14016b4ec` tests the dirty flag at `+0x268`. When the flag at `+0x280` is clear, it walks the list (`0x14016b689–0x14016b71a`), merges each record into the render list at context `+0x258` (`0x14016e9c0`, `0x14016eec0`), and then clears the dirty flag and the queue (`0x14016b72f–0x14016b75d`).

[code] Steam builds `<name>_XX_YY` names. S `0x1400a1500` formats `%s%s%s_%02d_%02d%s`, and sprite records carry the pair (`0x14014231a–0x140142334`, `0x140143f8f–0x140143fd0`). How the request's operands 4 and 5 reach those fields is not traced.

[data] The compiler's `fields-image` and `fields-symbol` recipes map source fields 0 to 7 one to one. `fields-trailing-empty` accepts nine fields only for a symbol name whose ninth field is empty.

[data] The Mahoyo corpus has 84 occurrences. These are static counts, not reachability.

## Differences

[code] The Switch pool holds 30 entries and drops duplicates. The Steam list has no cap and no duplicate check (T `0x7ac84–0x7acfc`; S `0x1401004ab–0x14016b75d`). A script cannot reproduce that suppression or the cap on Steam.

[inferred] Variant names, tint packing, duplicate suppression and resource limits may produce different results even when a script compiles on both builds. Successful compilation does not establish that the behaviour matches.

## Usage

[data] 487 occurrences in the corpus, none of them in dump/scr0001 to dump/scr0123. Non-empty fields: 2 in 11 statements, 3 in 2, 4 in 95, 5 in 100, 6 in 152 and 7 in 65. 107 statements set operand 4 or 5. Explicit tints number 65: `0x000000` 12 times, `0xFFFFFF` 11, `0xFF1313` 9, and 24 other colours. Operand 0 ranges from 0 to 39. All four nine-field statements leave the ninth field empty.

## Unverified

[inferred] Operand 6 is probably the colour grade preset, since it sits beside brightness and contrast in the same way as the preset in the Steam slot values. The way Steam's render consumer uses operands 2 to 5, and whether Steam treats tint 0 as black or as no tint, are not settled.

[inferred] Whether Steam reads the merged slot field from operand 0 is not traced.
