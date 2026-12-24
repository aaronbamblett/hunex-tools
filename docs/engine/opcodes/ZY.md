# ZY

ZY is a label marker. It sits after an alternate block of commands, so that a branch can rejoin the script there. It shows no text and plays no sound. Like ZZ, it carries a history suffix that the read and skip logic uses. Knife also marks ZY as the point where the stage backup is refreshed [knife].

The Steam build has no stock ZY opcode. The compiler treats ZY as a label, as it does ZZ; see the ZZ page.

Source spelling: `_ZYde301(LV01a00)`.

## Operands

| Position | Meaning | Values |
|---|---|---|
| 0 | Suffix: a history group and sequence, five hex digits. | For example `de301`. |
| 1 | Label name: the branch target. A label is defined only when the name is not empty [knife]. | A symbol such as `LV01a00`. |

## Using it

Example: `_ZYde301(LV01a00);` names a label that a branch can jump to, and records the suffix history.

- An `_IFP4` statement branches to a ZY marker placed after its alternate block [data] (see the IFP4 page).
- The label is a branch target; the history suffix is separate from the label [code] (see Differences).
- [knife] A ZY marker is a point where the stage backup is refreshed.

## Switch build

[code] Z handling decodes the same suffix as ZZ and ZD, stores the current and remembered group and sequence, and checks per-group history and skip data (T `0x77318–0x77358`, `0x77c98–0x77cb0`).

[code] A ZY marker sets a latch flag at T `0x7850c`.

[inferred] The latch consumer at `0x125a594` is not mapped, and nothing in the marker path reaches a display, so ZY shows no text.

## Steam build

[inferred] The compiler treats ZY as a label and keeps no runtime history position. The ZZ page covers the compiler treatment.

## Differences

[code] A named label and the suffix history are independent. Keeping the label reachable does not keep the shared Z state writes (T `0x77c98–0x77cb0`).

[inferred] Save, read and skip behaviour at a ZY label may differ from Switch without any visible difference in text.

## Usage

[data] ZY labels follow alternate blocks in the Tsukihime script corpus. The IFP4 page gives an example in `dump/scr0008.txt:1`.

## Unverified

[inferred] The consumer of the Switch latch flag is not mapped, and the read, skip and save history on Steam is not established.
