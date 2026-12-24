# WKOR

WKOR sets bits in a 16-bit script variable: it ORs a value into the variable's current value. It shows nothing and plays no sound. Scripts use it to set flags. On Switch, one of the persistent flags it sets gates whether a voice clip plays.

No stock Steam opcode is named WKOR, and the hunex-chs compiler has no single recipe for it. A Steam script can get the same arithmetic only from a sequence of VM operations. Those operations do not reproduce the Switch consumer of the flag.

Source spelling: `_WKOR(G022,2)`.

## Operands

| Position | Meaning | Values |
|---|---|---|
| 0 | Destination variable. | `F<n>` or `G<n>`, or an underscore compatibility name. The corpus uses only `G` destinations. There is no `C` case on Switch. |
| 1 | Value (the mask). | A literal. The corpus uses 1 and 2 [data]. |

## Using it

Example: `_WKOR(G022,2);` ORs 2 into G022.

- On Switch the statement ORs the value into the old word, stores the low 16 bits, and continues at once. It does not wait and has no direct audio or drawing effect [code] (T `0x7a914–0x7a91c`).
- On Switch, the native consumer at T `0x2d150` reads persistent G flags through the table at `0x231858` and gates an audio call at `0x2d24c` [code]. The corpus's G destinations appear in that table.
- [knife] also ORs the value into the variable and does not wait. Knife does not model the 16-bit store.
- On Steam, the OR is built from VM operations and returns at once. The native consumer at T `0x2d150` has no Steam counterpart in this reference, so a Steam build does not gate the voice clip on the flag [inferred].

## Switch build

[code] `destination,value` performs a 16-bit OR. Dispatch is at T `0x78514`, operand resolution at `0x7a83c–0x7a8b8`, destination selection at `0x7a8b8–0x7a910`, and the OR and store at `0x7a914–0x7a918`. F, G and underscore compatibility addresses are supported. This destination path has no C case.

[code] The native consumer at T `0x2d150` reads persistent G through the table at `0x231858`, and it gates an audio call at `0x2d24c`. The corpus's G destinations appear in that table.

## Steam build

[code] There is no single WKOR recipe. The arithmetic comes from the stock VM OR operation `0x26` (S `0x14007cf90`), the AND operation `0x25`, a flag read `0xEA` (S `0x14007dc00`) and the store `0xE9` (S `0x14007bed0`). The hunex-chs expression support emits them. F and G words are 32-bit, so the mask matters. These instructions return at once. They do not reproduce the native Switch consumer.

[data] None of the 250 Mahoyo raw CHS dumps contains a `0x26` call, though assignment and read primitives are present (`raw/1_0.chs@0xc4`, `raw/1_0.chs@0x7c08`). The absence of OR calls in that corpus does not mean the engine lacks the handler (S `0x14007cf90`).

## Differences

[code] The Steam lowering has no counterpart for the native audio check at T `0x2d150`. The G words share Steam's persistent variable storage, not Tsukihime's full system state (S `0x14007bf52`).

[data] The corpus has nineteen operands of 2 and two of 1. Hexadecimal forms such as `0x2`, `0xff` and `0xABCD` appear only in compiler regression inputs, not in authored corpus operands.

## Usage

[data] 21 lexical occurrences in the Tsukihime script corpus, of which 15 are early in the script (`dump/scr*.txt:1`). Example: `dump/scr0001.txt:1`, statement 3457, `_WKOR(G022,2);`, between a fade set-up and a voice playback. Every corpus destination is G. `dump/scr0082.txt` applies both authored G020 masks, 1 and 2.

## Unverified

[inferred] The Steam store handler at S `0x14007bed0`, which the OR sequence uses, is not checked here beyond the store it performs.

[inferred] Save persistence of the G flags, and the consumer side of the flags on both builds, are not established. The Switch audio gate at T `0x2d150` has not been observed in a capture.
