# SSW2

SSW2 makes one slot sway slowly from side to side and up and down, with the period varying between two limits. The motion is a sway, not a regular sine shake. Scripts use it for a slow, drifting movement. The sway runs in the background: the script does not wait for it, and it makes no sound. It is stopped by SSS2, which clears category 3.

Source spelling: `_SSW2(26,1,6,500,600,1,-1,0)`.

The Tsukihime Switch build uses this command. [code] Stock WoH.exe has no SSW2 opcode (see Steam build).

## Operands

| Position | Meaning | Unit or values | Default |
|---|---|---|---|
| 0 | Slot | 0 to 39; negative broadcasts; 40 and above install nothing | 0 |
| 1 | X amplitude | stage units | 7 |
| 2 | Y amplitude | stage units | 15 |
| 3 | First period | milliseconds, converted to frames as `trunc(3 × p / 50)` | 60 frames when absent |
| 4 | Second period | milliseconds, converted to frames as `trunc(3 × p / 50)` | 120 frames when absent |
| 5 | Flag | stored as given; the consumer's use is not identified | 1 |
| 6 | Lifetime | milliseconds, converted to frames as `trunc(3 × t / 50)`; -1 runs until stopped | -1 |
| 7 | Delay | milliseconds, converted to frames as `trunc(3 × t / 50)` | 0 |

## Using it

Example: `_SSW2(26,1,6,500,600,1,-1,0);` sways slot 26 with X amplitude 1 and Y amplitude 6, with a period between 500 and 600 ms, until stopped.

Traps:

- [code] Operands 3 and 4 are two periods, not one. Their roles within the sway are not identified [inferred]. Their absent defaults are 60 and 120 frames.
- [code] A finite lifetime (0 or more) is not installed at all while the byte at T `0x1354e50` is non-zero. The writer was not located, so the condition is unknown [inferred]. Lifetime -1 is not affected.
- [code] The start does not wait and makes no sound. A script that needs the sway to finish must wait separately.
- [code] SSS2 stops this sway. It clears the second bank, so a sine shake from SHK2 (category 2) on the same slot is cleared too.

## Switch build

[code] The parser is at T `0x8f1b0`. The slot defaults to 0 (`0x8f1ec`). A slot of 40 or above returns without installing (`0x8f208`). The defaults are X amplitude 7 (`0x8f2d4`), Y amplitude 15 (`0x8f2cc`), first period 60 frames (`0x8f350`), second period 120 frames (`0x8f348`), flag 1 (`0x8f3a0`), lifetime -1 (`0x8f24c`) and delay 0 (`0x8f23c`).

[code] Both periods are converted with `trunc(3 × p / 50)` when supplied (`0x8f320` to `0x8f330` and `0x8f374` to `0x8f384`). The flag is stored as given (`0x8f3b4`).

[code] A finite lifetime is tested by the same function as SQK2 (T `0x5b060`, reading the byte at `0x1354e50`) before the install (`0x8f240`, `0x8f270`). The parser calls the setter T `0x632f0` with category 3 (`mov w4,#3` at `0x8f3c8`), so the sway uses the second bank (table at T `0x235ed8`, entry 1). The setter converts the lifetime and delay with the same formula as SQK2.

### Mahoyo Switch

[code] The Mahoyo Switch build has no SSW2 dispatch, and its scripts never use the command [data].

## Steam build

[code] Stock WoH.exe has opcode `0x274` (STSW). The handler (S `0x140104520`) pops its fields and sets internal mode 5, which runs a generator with fixed amplitudes from 5 to 10, fixed periods from 60 to 120 frames and an extra y factor of 0.3. The command does not wait.

[inferred] STSW reads no script values, so it cannot reproduce SSW2's authored amplitudes, periods or strength.

[data] Mahoyo: 1 call to opcode `0x274` in the 250 Mahoyo script files (first at assembly line 14325 of `raw/nz3.chs`). This is a static count, not reachability.

## Differences

[code] Steam has one shake state per slot. Switch keeps two banks per slot. SSW2 uses the second bank.

[inferred] STSW has fixed parameters, so a Steam sway will not match an authored SSW2 sway.

## Usage

[data] 200 occurrences, 25 of them in `dump/scr0001.txt` to `dump/scr0123.txt`, out of 549 script-text dumps. These are static occurrences, not execution counts.

[data] Example: `dump/scr0035.txt` statement 400, `_SSW2(11,7,4,1000,2000,1,-1,0);`.

## Unverified

[inferred] The roles of operands 3, 4 and 5 within the sway have not been confirmed in game.

[inferred] Whether a sine shake from SHK2 on the same slot is stopped by SSS2 has not been checked in game.
