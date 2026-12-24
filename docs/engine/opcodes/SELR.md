# SELR

`_SELR` adds one row to the choice list that the next `_SELD` will show. It does not show anything itself and does not wait. Each row carries the value the script will branch on, the row's text, and an optional lock. The stock Steam opcode is `0x160`.

Source spelling: `_SELR(0,$042569)`.

## Operands

| Position | Meaning | Allowed values and default |
|---|---|---|
| 0 | Authored result value | The value `_GOTS` branches on. Surveyed values are 0 to 9. [data] |
| 1 | Row text | A text reference, such as `$042569`, or a string. [code] |
| 2 | Lock flag | Optional. 1 locks the row. Switch only. [code] |

## Using it

- [code] `_SELR` registers the row and carries on at once. It does not wait. Only `_SELD` waits for a choice.
- [code] A locked row stays in the list but cannot be chosen. Locking keeps the row; it does not remove it.
- [code] The value is what `_GOTS` sees. The displayed number is separate (see Switch build).
- [data] 824 uses in the corpus, 58 of them in `dump/scr0001.txt` to `dump/scr0123.txt`. Six of the 824 registrations are locked, two of them early in `dump/scr0070.txt`.
- [data] Example: `dump/scr0004.txt:1`, statement 2642, `_SELR(0,$042569);` is the first of three rows, after `_RDED` and `_ATSV` and before `_SELD` and `_GOTS`.

## Switch build

T addresses are offsets in the Switch module `main.bin`.

[code] The value is stored in a table of halfwords indexed by the row number (T `0x796dc`). Operand 2 is parsed at `0x796e0`. The lock byte for the row is set only when that operand equals 1 (`0x796e4` to `0x796f8`). The row count increases by one (`0x796fc` to `0x79700`). Registration then carries on, and selection and display belong to `_SELD`.

[code] Pointer selection rejects locked rows at T `0x817fc` to `0x81824`. Initial focus and directional navigation consult the same lock array (`0x81954`, `0x81998`, `0x81a1c`). Locking preserves the row. The lock does not remove it.

[knife] Knife numbers the rows with a prefix such as `1.` in English.

[inferred] Row numbers are shown as a prefix (T `0x795e0` to `0x79600`, a count-based selection that was not fully read). The tenth row onward is not settled.

[code] The row count is reset at T `0x57748`, inside the shared UI and message reset at `0x57280`. It is not reset by `_SELD`.

[code] No sound effect is made by the registration.

## Steam build

S addresses are virtual addresses in the stock Steam `WoH.exe`.

[code] Opcode `0x160`, handler at S `0x140049a40`. It pops the value from the stack, gets the text through `0x14007ba70`, and appends a row record. The handler returns 0 at `0x140049bec`. The record is kept on the VM at `+0x2508`, in the list at `+0x178` to `+0x180` (S `0x140049b6e` to `0x140049bd0`).

[code] The handler has no lock operand and does not wait for a selection. The hunex-chs recipe emits the text first, then the value. Choice display and input are deferred to the `0x161` handler (see `_SELD`).

[data] Mahoyo has 423 `0x160` instructions across 250 dumped CHS files. `raw/test_script.chs@0x2068` registers a scene-jump row after a string and a value of 0.

## Differences

[code] Switch has a lock operand and a lock array. The stock Steam handler has neither, so a lock flag has no effect on stock Steam.

[code] Switch numbers rows in the prefix, from its own row count. [inferred] The stock Steam handler adds no prefix.

## Unverified

- [inferred] Locked-row focus and confirmation on Steam, under keyboard and controller input, have not been checked against Switch.
- [inferred] Save and load behaviour of the row list on Steam has not been checked.
