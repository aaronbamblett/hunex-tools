# NOP_

NOP_ does nothing on screen or in sound. It only yields: the script stops running for this dispatch and continues at the next statement. Scripts use it, rarely, to let delayed set-up begin before the next command.

No stock Steam opcode exists for NOP_, so a script that uses it needs a patched executable to run in the Steam build.

Source spelling: `_NOP_()`.

## Operands

None.

## Using it

Example: `_NOP_();` placed after a second SPFC and before a delayed SEPL or CLO4 set-up, as in the corpus.

- On Switch NOP_ yields and continues at the statement that follows it. It does not restore the continuation pointer [code] (T `0x76720–0x7672c`, `0x7d00c–0x7d030`).
- On Steam, a NOP_ that is handled as a yield returns to the dispatcher and does not destroy the VM. It does not end the script [code] (S `0x14007e8ed–0x14007e907`, `0x14007e91a–0x14007e980`).
- NOP_ supplies no fixed delay in frames or milliseconds. The outer Steam loop can dispatch again within the same frame [inferred] (S `0x1400e8b23–0x1400e8bfa`).
- [knife] The commands after NOP_ run on the next frame. The same holds for CLO2 to CLO5, WTTM and END_.

## Switch build

[code] Operandless interpreter yield. T `0x76720–0x7672c` recognizes NOP_ and branches to `0x7d00c–0x7d030`, which returns the continuation that was already advanced. Unlike a retry, it does not restore the continuation register to its earlier value. It performs no drawing, audio or flag operation.

### Mahoyo Switch

[code] Witch on the Holy Night has the same yield. Its dispatcher compares the name at W `0x57500` and branches to the yield exit at `0x5fb68`, which returns from the interpreter [code]. The corpus has one NOP_ statement in that game [data].

## Steam build

[code] S `0x14007e8ed–0x14007e907` advances the VM's instruction pointer past the opcode before it calls the handler with the VM in RCX. A return of 2 leaves the VM in place and continues the dispatcher's list walk (S `0x14007e91a–0x14007e926`, `0x14007e980`). A return of 0 runs the post-command bookkeeping and continues at S `0x14007e870`. A return of 1 checks the tasks, and continues at once if none is pending (S `0x14007e850`). RTM_ ends the VM and is not an equivalent yield.

## Differences

[inferred] Both builds yield without a fixed delay. The code shows no visible difference, only a possible difference in dispatch order within a frame.

## Usage

[data] 1 lexical occurrence in the Tsukihime corpus, not early (`dump/scr0202.txt:1`). It is statement 1242, after the second SPFC (statement 1241) and before a delayed SEPL or CLO4 set-up. No second authored example exists.

## Unverified

[inferred] The Steam return codes 2, 0 and 1 are read from the dispatcher after its entry, and the entry itself is not described here.

[inferred] Ordinary and held-skip timing at `dump/scr0202.txt` statement 1242 has not been compared on Switch.
