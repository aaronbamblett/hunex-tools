# WKAD

WKAD adds a number to a script variable. It shows nothing and plays no sound, and it does not wait. Scripts use it to count, for example the page counter that message slots read to place lines. On Steam, adding to one of the message counters also issues a line feed, which is a visible step in the message layout.

On Steam, plain WKAD is opcode `0xEB`, which adds to a 32-bit word and does not truncate. On Steam, an add to a message counter, such as `F847` to `F853`, is compiled to message opcode `0x142` instead.

Source spelling: `_WKAD(F823,1)`.

## Operands

| Position | Meaning | Values |
|---|---|---|
| 0 | Destination variable. | `F<n>`: local word. `G<n>`: persistent word. `C<n>`: relative to F823 (Switch). |
| 1 | Increment. | A literal. The corpus uses 1, apart from outliers of +2 and -1 on words F078 and F079 [data]. |

## Using it

Example: `_WKAD(F823,1);` adds 1 to F823.

- On Switch the sum wraps modulo 65,536, and the statement continues at once [code] (T `0x7aa6c–0x7aa7c`).
- On Switch, `C847` with F823 = 1 adds to `F848` [code] (T `0x7aa14–0x7aa78`).
- On Steam, `_WKAD(F847,1)` is an immediate `0x142` line feed, and each one adds a line of blank space to the message layout [code] (S `0x14010b120`).
- On Steam, a later `_WKST(F847..F869,eq,0)` does not undo a `0x142` feed that is already issued [code] (S `0x14010b120`). The reset compiles to nothing. A line feed that Switch clears by reset can therefore stay on Steam.
- On Steam, `_WKAD(F823,1)` emits no arithmetic. The compiler tracks F823 as compile-time state [code] (hunex-chs recipe `_WKAD`).

## Switch build

[code] Add `destination,value`. The dispatcher is at T `0x786e4`, the relative C address at `0x7aa14–0x7aa28`, and the read, add and store at `0x7aa6c–0x7aa7c`. The add wraps modulo 65,536 and continues at once. It does not draw, play or wait.

[code] `F` and `G` are local and persistent 16-bit words. `C<n>` adds the signed value of F823 to n before it addresses F. Underscore compatibility indices 600 to 700 address `G[n-600]`, and other indices address `F[n]` (T `0x7aa14–0x7aa78`). `_D000` aliases F000 rather than a separate allocation. See the WKST page for both engines' full bank layout.

[knife] reads the add without the 16-bit wrap.

### Mahoyo Switch

[data] Witch on the Holy Night writes the same message counters directly, as `_WKAD(F848..F853,1)` (2,776 uses), where Tsukihime uses `C847`.

## Steam build

[code] A generic add is opcode `0xEB`, handler S `0x14007dce0`. It pops the bank, the index and the increment, resolves bank 2's 600 to 700 alias, and adds to a 32-bit F or G word. Bank 0 is the 1,280-word VM allocation and bank 1 is the 256-word system allocation. An out-of-range index does nothing. The return is 0, with no wait, audio or drawing (S `0x14007dd26–0x14007dda7`, `0x14007a921`, `0x1400cea03`).

[code] Compiler rules for the message counters (hunex-chs recipe `_WKAD`): `_WKAD(F823,1)` sets compile-time F823 to 1 with no emitted arithmetic. `_WKAD(F847..F853,1)` emits an operand-free `0x142`, which updates the native message state rather than these VM variables (S `0x14010b120–0x14010b1bf`). Any other flag falls through to the generic `0xEB` recipe.

[data] The Mahoyo raw corpus has 10 uses of `0xEB` and 3,285 uses of `0x142`. Example: `raw/wik_select_a.chs@0x360` adds 1 to F020, and `raw/1_0.chs@0x6f8` calls `0x142`.

## Differences

[code] Switch's add wraps at 16 bits. Generic Steam addition does not truncate to 16 bits (T `0x7aa1c–0x7aa78`; S `0x14007dd9d`).

[code] Switch's destination and width can both change: `C847` with F823 = 1 updates F848. On Steam, `F847` plus 1 is a native message operation, so the two builds do not share the same counter (hunex-chs recipe `_WKAD`).

[code] A reset of F847 to F869 does not cancel a Steam feed that is already issued. On Switch, the reset zeroes the slot before the message reads it. See Blank lines below.

### Blank lines

[code] On Switch, a page clear followed by seven `_WKAD(C847,1)` adds 7 to F847 before the first message, which leaves seven blank lines. A later block of `_WKST(F847..F869,eq,0)` resets those words before any message, so Switch draws none. On Steam each `_WKAD(F847,1)` is an immediate `0x142` feed, of 81 px, and the later reset does not remove it. A script that clears a page on Switch should not rely on a Steam reset to remove the blank lines.

## Usage

[data] 45,678 lexical occurrences in the Tsukihime script corpus, of which 9,867 are early in the script (`dump/scr*.txt:1`). `_WKAD(F823,1)` accounts for 42,589 and `_WKAD(C847,1)` for 3,075.

[data] Example: `dump/scr0001.txt:1`, statement 85, `_WKAD(F823,1);`, between the F1104 reset and the C847 and C859 resets before the next ZM message.

## Unverified

[inferred] Whether the Steam `0x142` feed reproduces every page and counter pattern of the Switch message words is not established. The message-feed owner counters that hold the native message state are not identified.
