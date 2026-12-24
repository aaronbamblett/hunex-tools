# GOTS

GOTS jumps to one label out of a list, chosen by a number. Scripts use it after a choice menu, with the chosen option as the selector. The selector is zero-based: 0 selects the first label, 1 the second, and so on. It shows nothing and plays no sound.

The Steam build has stock opcode `0x162`. Its compiler accepts at most 18 labels, and the handler jumps only for selectors 0 to 18. A value outside the labels behaves differently on the two builds; see Differences.

Source spelling: `_GOTS(_D000,SEL0_0,SEL0_1,SEL0_2)`.

## Operands

| Position | Meaning | Values |
|---|---|---|
| 0 | Selector: the variable that holds the option number. | A variable name, for example `_D000` (local F000 on both builds). |
| 1 onward | Labels, in option order. | Symbolic labels. Steam accepts 1 to 18 labels [code] (hunex-chs recipe `_GOTS`). |

## Using it

Example: `_GOTS(_D000,SEL0_0,SEL0_1,SEL0_2);` jumps to `SEL0_0` if the selector is 0, `SEL0_1` if 1, and `SEL0_2` if 2.

- Keep the selector inside the label count. A selector at or past the last label has no defined target on either build (see Differences).
- On Steam, labels are matched by position, and a label that is not supplied is filled with the sentinel `0xffffffff` [code] (the hunex-chs compiler). An in-range selector that points at a missing label jumps to that sentinel [code] (S `0x14004a0bf–0x14004a0c6`). Check that every selectable value has a label.
- The branch changes only the continuation and has no wait, draw or audio effect [code] (T `0x769f0`; S `0x140049e60`). The choice menu that sets the selector is a separate statement (SELD).

## Switch build

[code] `selector,label0,label1,...` is a zero-based computed local branch. T `0x769e8` matches the opcode. T `0x769f0` yields while the pending byte at `[0x3519d8]` is nonzero, and it skips in the mode set by `[0x351a28]` (`0x769f8–0x76a0c`). The path accepts an underscore compatibility selector. It resolves local or persistent aliasing, reads its 16-bit word, and then scans to the selected label (`0x76a68–0x76ae0`, `0x79ba8–0x7c310`).

[code] The selector word is read at T `0x76ac8`. Values 0 to 32766 count commas from the opcode token. The scan advances one comma per step and needs `value+1` steps before it copies the following token as the target name (`0x76ae4–0x76ca4`, copy at `0x79490–0x794e0`).

[code] Both paths null-terminate the name and call the shared name resolver T `0x592c0` (`0x7c304–0x7c310`). Its return replaces continuation register `x26`.

### Mahoyo Switch

[code] Witch on the Holy Night matches GOTS at W `0x577a4`. A match continues at W `0x577ac`, and any other name goes to the unknown-command path at W `0x57508`. The handler after the match is not checked on this page.

## Steam build

[code] The compiler reverses the supplied labels, pads missing targets with the sentinel `0xffffffff`, pushes the selector index and bank, and emits `0x162` (the hunex-chs compiler, recipe `_GOTS`).

[code] The handler at S `0x140049e60` pops the bank, the index and 19 target offsets. It resolves the bank and index (see below) and changes the instruction pointer when the signed selector is 0 to 18. Any other value falls through to the next statement (`0x14004a043–0x14004a0c9`). It returns 0, with no task or audio or draw action.

[code] Bank resolution (S `0x14004a043–0x14004a0a1`): bank 2 with index 600 to 700 reads `G[index-600]`. Every other bank and index reads `F[index]`. A bank-2 index outside 600 to 700 therefore reads F at its raw index. A null bank, or an index past the bank's count, loads an uninitialised stack slot before the same range test.

[code] The compiler accepts 2 to 19 operands in total, so it allows at most 18 authored labels, although the VM has 19 target slots (hunex-chs recipe `_GOTS`).

[data] Mahoyo has 78 `0x162` calls in 250 raw files. Example: `raw/test_script.chs@0x21d0`, which uses bank 2 index 0 after the target offsets.

## Differences

[code] The two builds diverge only outside the authored list, and in opposite directions.

- Switch, for a selector from 32767 to 65535, takes the selector's own spelling as the target name, and the resolver then misses. For 0 to 32766 past the label count, the empty name is resolved, and the resolver's miss path is taken. Neither case falls through, wraps or raises an error. The resolver's miss path continues at an address that no authored label produced (`0x593b8–0x593bc`).
- Steam falls through to the next statement for a negative selector or one of 19 or more. For an in-range selector with no label supplied, it jumps to `0xffffffff`.

[code] Both engines agree for in-range selectors from 0 to n-1, where n is the label count.

## Usage

[data] 170 lexical occurrences in the Tsukihime script corpus, of which 21 are early (`dump/scr*.txt:1`). The selector is `_D000` in all 170. Example: `dump/scr0004.txt:1`, statement 2645, `_GOTS(_D000,SEL0_0,SEL0_1,SEL0_2);`, after SELD and before the first ZZ choice label.

[data] The 170 calls sit in 101 files. 169 follow `_SELD` and one follows `_SELS`. At every call the selectable value is below the label count. Label counts run from 1 to 10, the highest selector value in use is 9, and all 817 labels are ZZ labels in the same script. No corpus call goes out of list.

## Unverified

[inferred] No corpus value reaches the out-of-list paths, so their behaviour is set only by the Switch code above.

[knife] describes a negative selector as selecting the first label, and a selector past the label count as a no-op. The Switch code does neither (T `0x76ac8–0x76ad4`, `0x593b8`). Knife describes the Japanese build, so the difference is open.
