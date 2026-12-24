# SQK2

SQK2 makes one slot's picture jitter. The slot is moved by random offsets that change at a regular refresh, so it shakes irregularly rather than swaying. Scripts use it for a jittery shake, such as a character shaking under a blow. The shake runs in the background: the script does not wait for it, and it makes no sound. It is stopped by SQS2, which clears category 1.

Source spelling: `_SQK2(-1,1,4,0,600,0,0,0,0)`.

The Tsukihime Switch build uses this command. [code] Stock WoH.exe has no SQK2 opcode (see Steam build).

## Operands

| Position | Meaning | Unit or values | Default |
|---|---|---|---|
| 0 | Slot | 0 to 39; negative broadcasts (see Using it); above 39 installs nothing | 0 |
| 1 | X amplitude | stage units | 15 |
| 2 | Y amplitude | stage units | 15 |
| 3 | Period | milliseconds; the refresh is at least 2 frames; negative gives 1 frame | 2 frames when absent |
| 4 | Lifetime | milliseconds, converted to 60 Hz frames as `trunc(3 × t / 50)`; -1 runs until stopped | -1 |
| 5 | Delay | milliseconds, converted to frames as `trunc(3 × t / 50)` | 0 |
| 6 | Unknown | read and stored; the consumer's use is not identified | 0 |
| 7 | Ramp-in time | milliseconds, converted to frames as `trunc(3 × t / 50)` | 0 |
| 8 | Unused | read by no Switch handler | 0 |

## Using it

Example: `_SQK2(-1,1,4,0,600,0,0,0,0);` jitters every slot that qualifies, with X amplitude 1, Y amplitude 4, lifetime 600 and no delay.

Traps:

- [code] A period of 0 is not "no jitter". Switch uses a refresh of at least 2 frames. A negative period gives one frame.
- [code] Operand 8 is read by no Switch handler. Write 0 there.
- [code] A finite lifetime (0 or more) is not installed at all while the byte at T `0x1354e50` is non-zero. Its writer was not located, so the condition under which this happens is unknown [inferred]. Lifetime -1 is not affected by this test.
- [code] The start does not wait and makes no sound. A script that needs the shake to finish must wait for it separately.
- [code] A negative slot broadcasts. Slot 0 receives it when its record is active, and slot 1 likewise. Slots 2 to 39 receive it when their record is active and their priority word is above 0, or when their requested-image halfword is not -1.

## Switch build

[code] The parser at T `0x8e9b0` reads the operands above with the defaults in the table. Slot above 39 returns with nothing installed (`0x8ea10`, `0x8ebf4`). Amplitudes default to 15 (`0x8eabc`), lifetime to -1 (`0x8ea54`), delay to 0 (`0x8ea44`), and an absent period to 2 frames (`0x8eb24`).

[code] Period: a negative value gives 1 frame (`0x8eb4c`). Values 0 to 16 give 2 frames, because `trunc(3p/50)+1` is 1 and the floor is 2. Larger values give `trunc(3p/50)+1` (`0x8ece4` to `0x8ecf4`).

[code] The parser stores operand 7 as the ramp-in frames, and a lifetime value that is stored only when the lifetime is 0 or more and operand 7 is 16 or less (otherwise 0; `0x8eb84`). It passes the block to the setter T `0x632f0` with category 1 (`mov w4,#1` at `0x8ebe0`). The setter receives the raw lifetime and delay and converts them with `trunc(3 × v / 50)`. A negative lifetime is stored as `0xffff`, meaning run until stopped (`0x63394`).

[code] For an explicit slot the parser then writes 1 to a halfword at F996 (T `0x8ebf0`; the F array base is the pointer at `0x351300`, which holds `0x1251b5a`, and `0x7c8/2` is 996). The function that reads F996 is not identified.

[code] Broadcast (slot negative) runs the loop at T `0x8ec20` onward. Slot 0 is applied when the active word of its record (`[0x9d3b90+0xc]`) equals 1. Slot 1 is applied the same way on its record. Slots 2 to 39 are applied as described under Using it. Each applied slot calls the setter with category 1.

[code] The consumer T `0x3e270` (random branches at `0x3e56c` and `0x3e7d4`) produces the sprite displacement with the fade controls. The start is asynchronous and returns to dispatch, and no audio request is made.

### Mahoyo Switch

[code] The Mahoyo Switch build has no SQK2 dispatch, so the statement is skipped there.

## Steam build

[code] Stock WoH.exe has no SQK2 opcode. The stock opcodes for the nearest commands are STQK (`0x270`), STQS (`0x272`) and STSW (`0x274`). The stock executable's command table does not register an SQK2 number.

[data] Mahoyo: 614 calls to opcode `0x270` in the 250 Mahoyo script files (first in `raw/1_0.chs`). These are static counts, not reachability.

## Differences

[code] Steam has one quake state per slot. Switch keeps two banks per slot (the table at T `0x235ed8`). SQK2 uses the first bank, category 1.

[inferred] Requested-image eligibility, the exact displacement scale and the equality of the random streams on the two builds have not been measured.

## Usage

[data] 1236 calls in all, 100 of them in `dump/scr0001.txt` to `dump/scr0123.txt`, out of 549 script-text dumps. These are static occurrences, not execution counts.

[data] Example: `dump/scr0001.txt` statement 216, `_SQK2(-1,1,4,0,600,0,0,0,0);`.

## Unverified

[inferred] Finite delay, fades and expiry have not been checked in game. The in-game timing runs used a lifetime of -1.

[inferred] Whether the broadcast path writes F996 has not been checked.

[inferred] Per-bank stop isolation between SQK2 and the second-bank shakes has not been confirmed in game.
