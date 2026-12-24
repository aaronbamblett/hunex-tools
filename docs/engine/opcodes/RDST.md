# RDST

`_RDST` marks that the player has entered a scene. It sets a bit in a persistent read bank that is separate from completion. Nothing on screen reads that bank in the Switch build. The stock Steam opcode is `0x128`, a native read-bit primitive that does not apply Switch's index rules.

Source spelling: `_RDST(486)`.

## Operands

| Position | Meaning | Allowed values and default |
|---|---|---|
| 0 | Index of the entry bit | 0 to 575. A missing operand, or a value outside that range, makes no write. [code] |

## Using it

- [code] `_RDST` sets a bit and carries on at once. It draws nothing, plays no sound and does not wait.
- [code] On Switch, the entry bit does not affect the flowchart visibility test. That test reads the completion word and a history range, not this bank (T `0x10a34` to `0x10a58`).
- [data] 530 uses in the corpus, 122 of them early. Example: `dump/scr0001.txt:1`, statement 10, `_RDST(486);`. It follows flag initialisation and precedes `_RTST`, effect clearing, `_ATSV` and `_RDAS`.

## Switch build

T addresses are offsets in the Switch module `main.bin`.

[code] The dispatcher at T `0x7795c` to `0x77974` calls `0x8faf0`. The handler checks that operand 0 is present (`0x8fb0c`) and that it is at most `0x23f` (575) (`0x8fb20` to `0x8fb24`). For a valid index it ORs `1 << (index & 15)` into the persistent halfword bank. The bank is reached through the pointer at T `0x351550`, which holds `0x1252faa`, and the word used is `110 + (index >> 4)` (`0x8fb28` to `0x8fb50`). It returns 0 and resumes ordinary dispatch, with no task and no drawing or audio call (`0x8fb54` to `0x8fb60`, `0x77974`).

[code] The getter at T `0x8fb70` to `0x8fba0` reads the same bank. The completion bank that `_RDED` writes is a different bank, at word `0x12c` (see `_RDED`). The local session bank that `_RTST` writes is also separate.

[knife] Knife describes this bit as the flowchart's visited mark for the node. Our reading of the visibility test at T `0x10a34` does not read this bank, so the consumer of the bit is open (see Unverified).

## Steam build

S addresses are virtual addresses in the Steam `WoH.exe`.

[code] The hunex-chs recipe for `_RDST(n)` pushes n and calls opcode `0x128`. The handler at S `0x140109910` consumes the index. If the VM has an owner and the index is below the container's bit count, it sets a bit in the buffer at container `+0x10`, at byte `index>>3` and bit `index&7` (`0x140109927` to `0x140109962`). The container is reached through VM `+0x10`, then owner `+0xc8`, then `+0x28`. The handler returns 0 at once (`0x140109964`). It has no visual, audio or wait task.

[data] Mahoyo uses `0x128` 205 times. `raw/1_0.chs@0x7bdc` sets index 0 after a timer sequence. These are native read-bit calls. They do not show which Tsukihime bank each index belongs to.

## Differences

[code] Switch checks that the index is present and at most 575, then sets its bit in its own persistent bank. Steam's handler does not check against 575. It checks only against the container's bit count.

## Usage

[data] 530 uses in total, 122 of them early. See Using it for the example.

## Unverified

- [inferred] What reads the entry bit on Switch. Knife calls it the flowchart's visited mark, but the visibility test at T `0x10a34` does not read it.
- [knife] On the Witch build, knife sets a word at 130 plus n/16 that it treats as the title's completion test. Our Tsukihime reading is an entry marker, and the two builds have not been compared.
- [inferred] Index 557 (`dump/scr0519.txt`) has not been checked. Its scene opens with a completion gate, and a test start does not pass it.
- [inferred] The native consumers outside scripts have not been fully audited (T `0x8fb28` to `0x8fb50`).
