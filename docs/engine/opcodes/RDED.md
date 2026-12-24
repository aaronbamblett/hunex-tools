# RDED

`_RDED` records that the player has completed a flowchart node, which is the validated completion write. The write succeeds only for the node that is running, and only in a session that has set its entry bit with `_RTST`. If the replay flag is set, a successful completion also ends the scene, as a replay does. The stock Steam build has no validated equivalent, so Steam scripts cannot use this check.

Source spelling: `_RDED(486)`.

## Operands

| Position | Meaning | Allowed values and default |
|---|---|---|
| 0 | Completion ID (the flowchart node) | 0 to 575. It must equal the current node, which the scene transition sets, and its session bit must be set by `_RTST`. An absent or out-of-range value marks nothing and returns 1. [code] |

## Using it

- [code] A completion is marked only when the ID matches the current node and its session bit is set. A rejected ID marks nothing.
- [knife] In knife's flowchart model, `_RDED` finishes the node, and a gallery replay ends there.
- [code] On Switch, if the flag F24 is nonzero (the scene is being replayed), a successful completion runs the scene teardown and yields. This is a replay end, not a normal scene end.
- [data] 550 uses in the corpus, 123 of them early. Example: `dump/scr0001.txt:1`, statement 8433, `_RDED(486);`. It follows the final sprite clearing and fade, and precedes the scene jump or return.

## Switch build

T addresses are offsets in the Switch module `main.bin`.

[code] The dispatcher at T `0x78d38` calls the validator at `0x8f910`. The validator checks that operand 0 is present and at most `0x23f` (575). It requires the ID to equal the current node in F110 (the halfword at `+0xdc` from the script-variable base `0x1251b5a`, reached through the pointer at T `0x351300`). It then requires the session bit that `_RTST` sets. A success ORs `1 << (index & 15)` into the persistent completion word `0x12c + (index >> 4)` of the bank at the pointer T `0x351550`, and returns 0. A rejection returns 1 (`0x8f930` to `0x8f9b4`).

[code] The transition row writer at T `0x92cf8` stores the mapped destination into F110 as the current node. [inferred] It does this whether or not a history row matches.

[code] The marking helper draws and plays nothing. [inferred] Other readers of the completion bank include RDAS, IFUR and the native flowchart checks.

[code] On a successful mark, the dispatcher checks F24 at T `0x78d48` to `0x78d50`. If F24 is nonzero, it clears the halfword at `[0x3515d8]`, calls the teardown `0x5eb20`, sets execution state 2 at `0x1354e8c` and yields through `0x7d00c` (`0x7c858` to `0x7c880`). The teardown resets twenty display-slot records, calling the stop routine `0x9a7a0` for each one, and then tears down several audio categories and effect groups (`0x5eb20` to `0x5ecc4`). A single wait cannot reproduce that cleanup. The Switch scene return (`_RTM_`) calls the same teardown.

## Steam build

S addresses are virtual addresses in the Steam `WoH.exe`.

[code] There is no validated-completion equivalent in the stock build. Native opcode `0x128` at S `0x140109910` sets a native read bit immediately. The general persistent-bit write at `0x14007e5e0` serialises through the system writer at `0x140036b30` (`0x140036da1` to `0x140036df3`). Neither checks the current node or the session bit, and neither runs the Switch cleanup.

[data] Mahoyo has 205 native `0x128` calls, for example `raw/1_0.chs@0x7bdc` with index 0. These use the nearest bit primitive. No stock RDED recipe or handler was identified.

[code] The native scene return is opcode `0xf4`, at S `0x14007ddd0`. `_RTM_` compiles to it.

## Differences

[inferred] On Switch, a completed replay tears the scene down: the display slots are cleared, the effect is stopped, the audio categories stop, the story execution state is set to 2, and control yields out. On Steam, a stock completion writes only the bit, so a replay that reaches `_RDED` continues into the script tail with the slots and audio still live.

[inferred] The Steam equivalent of the Switch lifecycle is not established. Native bit and flag access (S `0x14007dc00` and `0x14007e5e0`) does not provide it.

## Usage

[data] 550 uses in total, 123 of them early. Example: `dump/scr0001.txt:1`, statement 8433, `_RDED(486);`. Another common pattern marks completion before `_ATSV` and a choice (`dump/scr0123.txt:1`).

## Mahoyo Switch

- [knife] Knife reports that its Witch on the Holy Night build does not implement `_RDED`; the command falls through to the default case.
- [inferred] A search of the Mahoyo Switch code was not run for this command.

## Unverified

- [inferred] Persistence of the completion bit after a validated completion, for example G179 bit 5 after ID 533, has not been checked on either build.
- [inferred] The effect of a mismatched current node, and of an absent session bit, has not been observed on Switch.
- [inferred] What the player sees after a Switch replay ends, including the landing screen, has not been captured.
