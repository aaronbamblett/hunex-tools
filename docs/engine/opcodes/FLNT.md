# FLNT

FLNT starts a falling-sprite overlay: small sprites drift down over the whole screen. Scripts use it for a scene that needs falling debris. The statement takes no operands and does not wait.

Source spelling: `_FLNT();`.

## Switch build

[code] The Mahoyo Switch build dispatches FLNT at W `0x57fb0` (the code is `LNT`, constant `0x4c4e54`). The helper at W `0x6e750` starts the overlay with effect 1 and zero frames, so it appears at once. The helper returns zero, so the script does not wait.

[data] Tsukihime's Switch build dispatches the command (T `cmp 0x77390`), but no Tsukihime script calls it.

[knife] Knife describes the effect as falling banknotes in Witch on the Holy Night.

## Steam build

[code] Opcode `0x390` (recipe `_FLNT:source`, no operands, call 912). The handler is at S `0x140106540`. It sets the overlay fields to start kind 0: `+0xd8` to 1, the qword at `+0xdc` to 1 (which also clears `+0xe0`, so the kind is 0), and `+0xe4` to 0. It returns 0 and creates no wait.

## Differences

[code] Both builds start the overlay at once, with no fade and no wait. The Switch build calls the shared overlay helper directly. The Steam build writes the overlay fields instead. Its kind 0 is the Switch effect 1 under a numbering that is one lower [inferred].

## Usage

[data] 1 call in the Mahoyo corpus, `_FLNT();`. This is a static count, not an execution count.

## Unverified

[inferred] The visual result of Steam kind 0 has not been compared with the Switch effect 1.
