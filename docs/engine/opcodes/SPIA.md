# SPIA

SPIA has no visible effect on the Switch build, where the engine skips it. On Steam, its opcode (`0x300`) stores its one operand in engine state. The statement does not wait.

Source spelling: `_SPIA(N);`.

## Operand

One integer. The Steam handler stores it without a range check. The meaning of the value is unknown. [inferred]

## Switch build

[data] Neither the Tsukihime nor the Mahoyo Switch main dispatcher has a site for the code, and a scan for its packed constant found no compare in either `main.bin`. The engine skips the statement.

[knife] Knife treats SPIA as a no-op: it falls to the dispatcher's default case on Witch on the Holy Night.

## Steam build

[code] Opcode `0x300` (recipe `_SPIA:source`, one integer operand, call 768). The handler is at S `0x140105480`.

[code] The handler pops the operand. It sets `+0x70`, `+0x74` and `+0x78` of the engine state to 1, stores the operand at `+0x7c`, clears the qwords at `+0x80` and `+0x88`, and clears the dword at `+0x90`. It returns 0 and creates no wait.

[code] The flags at `+0x70` and `+0x74` are also set by the whole-screen shake (SHOK), but SHOK's other fields are at `+0xa8` to `+0xc8`, and SPIA does not write those.

## Differences

[code] The Switch build skips the statement. The Steam handler writes engine state, and two of its flags are the ones the screen shake uses.

## Usage

[data] 29 calls in the Mahoyo corpus, none in Tsukihime. These are static counts, not execution counts.

## Unverified

[inferred] What the Steam fields at `+0x70` to `+0x90` do once SPIA sets them, and whether any of them changes what is drawn on screen.
