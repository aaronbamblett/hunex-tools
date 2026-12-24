# WKST

WKST sets a script variable to a value. It shows nothing and plays no sound, and it does not wait. Scripts use it to clear page counters, set flags and read back state. Some of the variables it writes are read by the engine itself, so a write can change what the player sees later.

On Steam the generic assignment is opcode `0xE9`, which stores a 32-bit word. Some message counters are compiled to message opcodes instead, so the Steam build does not always store the value at all. See Steam build.

Source spelling: `_WKST(F823,eq,0)`.

## Operands

| Position | Meaning | Values |
|---|---|---|
| 0 | Destination variable. | `F<n>` local word, `G<n>` persistent word, `C<n>` relative to F823 (Switch), or an underscore compatibility name such as `_D000`. |
| 1 | Operator. | `eq` is the only form in the corpus. Other operators are not established on Switch [code] (T `0x7a540–0x7a544`). |
| 2 | Value. | A literal or a variable. |

## Using it

Example: `_WKST(F823,eq,0);` sets F823 to 0, which starts a new page count.

- On Switch the value is stored as its low 16 bits [code] (T `0x7b36c`).
- On Switch `C<n>` addresses F[n + F823], not F[n] [code] (T `0x7b324–0x7b36c`).
- On Steam the generic store is 32-bit, so values wider than 16 bits are kept [code] (S `0x14007bfb5`).
- On Steam, `_WKST(F847..F870,eq,0)` and `_WKST(F848..F854,eq,63)` compile to nothing [code] (hunex-chs recipe `_WKST`). Those writes do not reach the Steam message state, so a Steam script cannot rely on them to clear it.

## Switch build

[code] Assign `destination,operator,value`. The dispatcher is at T `0x77104`, the operator is parsed at `0x7a52c`, and the value at `0x7b270`. The destination is resolved and stored at `0x7b2fc–0x7b388`. The `eq` form reads operand 2, resolves a literal or a variable, and stores its low 16 bits.

[code] `F<n>` is a local 16-bit word at `0x1251b5a + 2*n`, and `G<n>` is a persistent 16-bit word at `0x1252faa + 2*n`. `C<n>` is F[n + F823], with F823 read as a signed value (T `0x7b324–0x7b36c`). Underscore compatibility destinations, including `_D000`, use `G[n-600]` for n from 600 to 700 inclusive, and `F[n]` otherwise. `_D000` is not a separate allocation.

[code] Assignment returns to ordinary dispatch at T `0x76730` and has no drawing, audio or wait (T `0x7b36c–0x7b370`). Engine code that reads these words can change later presentation.

### Window styles

[code] The message-window backdrop is chosen by the effective style. On Switch that style is F1109 when the locale check at T `0x2f100` passes and F1109 is positive, and F1105 otherwise (T `0x3a958–0x3a960`). The check passes in every locale except Japanese and Chinese.

[data] Static counts of F1105 across the 549 scripts: style 1 covers 2,192 messages, style 2 covers 771, and style 0 covers 38,973.

## Steam build

[code] Generic assignment is opcode `0xE9`, handler S `0x14007bed0`. Its stack inputs are the value, an operator string, the index and the bank. The handler pops the operator string but does not compare it, and stores the value (S `0x14007bf0a–0x14007bf27`). It returns 0 at once.

[code] Bank 0 is F: 1,280 32-bit VM variables (S `0x14007a921–0x14007a941`). Bank 1 is G: 256 32-bit system variables (S `0x1400cea03–0x1400cea23`, `0x14007bf52–0x14007bf71`). Bank 2 (`_D`) aliases indices 600 to 700 to G[0] to G[100], and all others to F (S `0x14007bf2a–0x14007bf45`). The source parser has no C bank. An invalid ordinary index skips the store.

[code] F024, F025 and F026 update native control fields, and F1104 to F1109 update message fields (S `0x14007bfb5–0x14007c0b6`). Message recipes omit many zero and 63 assignments, keep F823 as compile-time state, or emit the message task `0x141` on reset (hunex-chs recipes `_WKST`; S `0x14010b030`).

[data] Mahoyo has 3,057 calls to `0xE9` and 7,409 calls to `0x141` in its 250 raw CHS files. These are bytecode calls, not recovered source statements.

## Differences

[code] Switch stores truncate to 16 bits, and generic Steam stores keep 32 bits. Steam also gives native meaning to some indices that Switch treats as plain script state (T `0x7b36c`; S `0x14007bfb5`).

[code] A reset of the message counters does not undo a Steam message feed that was already issued. See the WKAD page.

[inferred] Relative message, read and skip state needs behavioural checks. Compiling renamed operands does not prove equivalence. The Steam message tasks are not an implementation of Switch's C array (T `0x7b324`; S `0x14010b030`).

## Usage

[data] 487,855 lexical occurrences in the Tsukihime script corpus, of which 107,870 are in scr0001 to scr0123 (`dump/scr*.txt:1`). C847 and C859 are the only C references.

[data] Example: `dump/scr0000.txt:1`, statement 2, `_WKST(F823,eq,0);`, after START and before the message-flag resets. Typical dialogue also resets C847 and C859 after incrementing F823 (`dump/scr0001.txt:1`, statements 85 to 89).

## Unverified

[inferred] Whether the Steam assignment handler at S `0x14007bed0` ignores its operator string is not settled from the handler's entry.

[inferred] Safe Switch bank bounds, the complete native consumers and the save lifecycle are not established. A Steam restore copies only the saved count of F words, so tail words can stay stale (S `0x14007b24f–0x14007b279`).
