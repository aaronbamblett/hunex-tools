# SHK2

SHK2 makes one slot sway in a regular sine wave. The picture moves smoothly back and forth, unlike the irregular jitter of SQK2. Scripts use it for a steady shake. The shake runs in the background: the script does not wait for it, and it makes no sound. It is stopped by SHS2, which clears category 2.

Source spelling: `_SHK2(17,0,3,300,-1,0)`.

The Tsukihime Switch build uses this command. [code] Stock WoH.exe has no SHK2 opcode (see Steam build).

## Operands

| Position | Meaning | Unit or values | Default |
|---|---|---|---|
| 0 | Slot | 0 to 39; negative broadcasts; 40 and above install nothing | 0 |
| 1 | X amplitude | stage units | 0 |
| 2 | Y amplitude | stage units | 15 |
| 3 | Period | 60 Hz frames, `trunc(3 × p / 50)` | 18 frames when absent |
| 4 | Lifetime | milliseconds, converted to frames as `trunc(3 × t / 50)`; -1 runs until stopped | -1 |
| 5 | Delay | milliseconds, converted to frames as `trunc(3 × t / 50)` | 0 |
| 6 | Controls | stored as given; the consumer's use is not identified | 0 |
| 7 | Fade-in | milliseconds, converted to frames as `trunc(3 × t / 50)` | 0 |
| 8 | Modulation | stored as given; the consumer's use is not identified | 1 |

## Using it

Example: `_SHK2(17,0,3,300,-1,0);` sways slot 17 with Y amplitude 3 and no X movement, over a period of 300 ms, until stopped. Operands 6 to 8 are absent, so they take their defaults.

Traps:

- [code] A period given in operand 3 is converted with `trunc(3 × p / 50)`. Its absent default is 18 frames.
- [code] A finite lifetime (0 or more) is not installed at all while the byte at T `0x1354e50` is non-zero. The writer was not located, so the condition is unknown [inferred]. Lifetime -1 is not affected.
- [code] The start does not wait and makes no sound. A script that needs the shake to finish must wait separately.
- [code] SHS2 stops this shake, and it also clears a category-3 sway (SSW2) on the same slot, because both use the second bank.

## Switch build

[code] The parser is at T `0x8eda0`. The slot defaults to 0 (`0x8ede4`). A slot of 40 or above returns without installing (`0x8ee00` to `0x8ee04`). The defaults are X amplitude 0 (`0x8efcc`), Y amplitude 15 (`0x8ef5c`), period 18 frames (`0x8ef74`), lifetime -1 (`0x8ee84`), delay 0 (`0x8ee38`), controls 0 (`0x8ee4c`), fade-in 0 (`0x8ee60`) and modulation 1 (`0x8ee74`).

[code] A supplied period is converted with `trunc(3 × p / 50)` (`0x8f000` to `0x8f024`). The parser does not clamp it to a minimum in the code read here. Fade-in is converted the same way (`0x8eee4` to `0x8eefc`).

[code] Before the install, a finite lifetime is tested by the same function as SQK2 (T `0x5b060`, reading the byte at `0x1354e50`). For an explicit slot the parser calls the setter T `0x632f0` with category 2 (`mov w4,#2` at `0x8ef94`), then writes 1 to F996 (the same halfword as SQK2, at `0x8efa8`).

[code] Category 2 maps to the second bank (table at T `0x235ed8`, entry 1). The setter converts the lifetime and delay with the same formula as SQK2 and stores -1 as `0xffff`.

[code] The consumer is the sine branch of the effect routine (T `0x3e270`). The start returns to dispatch and makes no audio request.

### Mahoyo Switch

[code] The Mahoyo Switch build has no SHK2 dispatch, so the statement is skipped there.

## Steam build

[code] Stock WoH.exe has no SHK2 opcode. The nearest stock command is STQK (`0x270`) in mode 2, which runs the sine branch of the callback. The stock fields do not carry SHK2's controls or modulation, so the two do not match exactly [inferred].

## Differences

[code] Steam has one shake state per slot. Switch keeps two banks per slot. SHK2 uses the second bank.

[inferred] The exact displacement scale and the equality of the sine phase on the two builds have not been measured.

## Usage

[data] 125 occurrences, none in `dump/scr0001.txt` to `dump/scr0123.txt`, out of 549 script-text dumps. These are static occurrences, not execution counts.

[data] Example: `dump/scr0140.txt` statement 3542, `_SHK2(17,0,3,300,-1,0);`.

## Unverified

[inferred] Finite delay, fades and expiry have not been checked in game. The in-game runs used a lifetime of -1.

[inferred] Whether a category-3 sway on the same slot is stopped by SHS2 has not been checked in game.
