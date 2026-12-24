# SPRC

Releases the image pieces that earlier SPRD and SPFC requests prepared, so their memory can be reused. It shows nothing, plays no audio and does not wait. Steam opcode `0x221` is a stock WoH.exe opcode [code].

Source spelling: `_SPRC()`.

## Using it

Example: `_SPRC();` releases the pieces prepared before it. It takes no operands [code] and has no visible effect [knife]. The corpus example is dump/scr0083.txt, statement 169.

Traps:

- [code] On Switch the command releases every prepared record, not one slot's. On Steam it flags each slot that has a live record (see Steam build).
- [code] The command does not wait and plays no audio on either build.
- [data] Corpus: 85 calls in total, 5 of them in dump/scr0001 to dump/scr0123. These are static counts, not reachability.

## Switch build

[code] Operand-free dispatch at T `0x79500` calls `0x57210`, then returns to `0x76730`. `0x57210` walks the 30 records of the shared pool, with ids at `0x1355058` (`0x57230–0x57264`). For each record with a positive id, it releases the resource with `0xb5730`. It then clears the id and the fields at `+0x78`, `+0xf0` and `+0x168`, and sets the field at `+0x1e0` to `0xffffff`.

## Steam build

[code] Opcode `0x221` maps to S `0x1400ffc40`. It takes no operands and reads no stack value. It walks slot indices 0 to 63. For each index, it reads the matching record in the second table at `[context+0x238]`, which has 0x58 bytes per record. Only when that record's first field and its `+0x50` field are both nonzero, it sets the slot's preparation record: `+0` to 1, the dirty flag at `+0x1c8` to 1 and the clear-request flag at `+0x21c` to 1 (`0x1400ffd17–0x140100225`).

[code] After the walk, the handler sets two context flags, at `+0x268` and `+0x280`, to 1, and returns zero (`0x140100209`, `0x140100213`, `0x1401001f8`). It frees nothing itself.

[inferred] Those are the same two flags that the SPFC list consumer at S `0x14016b4ec` tests, so SPRC may release through that consumer. The consumer's handling of `+0x280` is not settled.

## Differences

[code] Switch releases the shared 30-record pool directly. Steam marks per-slot requests for a later consumer to act on.

[inferred] The timing of each build's release, and what happens to a prepared piece that is still on screen, may differ (see Unverified).

## Unverified

[inferred] The Steam consumer's release path and its timing are not traced.

[inferred] Whether a visible sprite keeps its prepared piece after SPRC is not settled on either build. Settling it needs the live sprites and their resource handles recorded just before and after the call on both builds.
