# SHOK

SHOK shakes the whole stage. The picture swings sideways and up and down with a damped sine, starting at full size and dying away over its cycles. The message window and its text stay in place. The script does not wait for the shake, and it makes no sound. SHOK has a stock Steam opcode, `0x340`, so an unmodified WoH.exe runs it. Stop a shake early with `SHAF`.

Source spelling: `_SHOK(x, y, period, repeat, delay)`.

## Operands

| Position | Meaning | Unit or values | Default |
|---|---|---|---|
| 0 | X amplitude | Script units, scaled like a sprite position (640/1280) [code]. One unit is 4 pixels at 1920 by 1080 [inferred]. | 0 |
| 1 | Y amplitude | The same, scaled by 480/720 [code] | 0 |
| 2 | Period of one cycle | milliseconds; 3 × period / 50 frames at 60 Hz [code] | 300 |
| 3 | Repeat | number of cycles over the decay [code] | 3 |
| 4 | Delay | milliseconds; 1 or more waits before the shake starts [code] | 0 |

Operand 4 is read as a signed 16-bit value (T `0x5fab8`) [code].

## Using it

Example: `_SHOK(1,3,100,18);` shakes the stage with X amplitude 1 and Y amplitude 3, a period of 100 ms and 18 cycles. The shake lasts trunc(3 × period × repeat / 50) frames at 60 Hz.

Traps:

- [code] The shake moves the whole stage, not one layer. [knife] `SHK2` shakes a single layer.
- [code] A period of 0 gives a one-frame cycle.
- [code] A repeat below 1 counts as 1 for the decay, but the length still uses the value as entered. A negative repeat gives a negative length, which never counts down. The shake then decays to zero over one cycle and stays active at zero output until `SHAF` or a new `SHOK`.
- [code] A delayed `SHOK` counts its delay down while another shake keeps running, then takes over from it.

## Switch build

[code] Dispatch at T `0x7927c` to `0x79294` calls the handler at T `0x5f260`, unless the global suppression flag is set. The handler reads the operands with the defaults in the table, calls T `0x30020` with mode 1 (the only mode `_SHOK` reaches), and returns zero. It installs no wait (T `0x5fb04`).

[code] A delay of 1 or more is stored as a pending request: the delay at T `0x9e5368` and the parameters at `0x9e536c`. Each frame the delay counts down by the frames rendered × 1000 / 60 ms (T `0x3010c` to `0x30148`). When it reaches zero the request starts the shake as below.

[code] A delay below 1 starts the shake at once (T `0x30048`). The active flag is set, both outputs are zeroed, and the record is set as follows:

- total length: trunc(3 × period × repeat / 50) frames;
- cycle: 3 × period / 50 frames, or 1 if that is zero;
- repeat: max(repeat, 1);
- phase 0 and decay factor 1.0;
- X and Y amplitudes, stored as given (T `0x300cc`).

[code] Each frame (T `0x300e0`) the total drops by the frames rendered, and the record clears once it reaches zero or below. The phase rises by 2π × frames / cycle. The decay falls by frames / (cycle × repeat), to a floor of 0. The offsets are the sine of the phase times the amplitude times the decay: X × 0.5 and Y × 2/3 (the 640/1280 and 480/720 scales). Both axes share one phase and one decay.

[code] The offsets feed the global stage offset. While the shake is active the message window and its text use a fixed layout value, so they do not move.

### Mahoyo Switch

[code] The Witch build (Mahoyo's Switch version) dispatches `SHOK` at W `0x5a060`, which branches to W `0x5adbc`, and that block calls `0x3fe70` at W `0x5adc8`.

## Steam build

[code] Opcode `0x340`, handler at S `0x1401054e0`. It pops five values from the argument stack, top first. The first value popped is stored as X in the global context at +0xb0, then Y at +0xb4, period at +0xbc, repeat at +0xc0 and delay at +0xc4. It sets the request flags at +0x70, +0x74, +0xa8 and +0xc8 to 1 and returns zero, so the script does not wait.

[code] The compiler recipe `_SHOK:source` (H `_SHOK:source`) takes four operands. It pushes 0 for the delay, then the repeat, the period, Y and X, so X is on top and the stack is read in the order above. `_SHOK:source5` (H `_SHOK:source5`) takes five operands. The handler itself has no defaults.

[data] 87 static occurrences of opcode `0x340` in the 250 Mahoyo script dumps (`raw/*.chs`). These are static counts, not reachability.

## Differences

Both builds take the same five values. The Switch curve is decoded above. The WoH.exe update that runs after `0x340` is not read here, so the two curves have not been compared.

[knife] The knife engine writeup's shake module gives the same start rule, the same frame count (3 × period × count / 50) and the same shared sine with a linear fade.

## Usage

[data] 870 calls in the Tsukihime script dumps, 39 of them in scr0001 to scr0123. 258 of the calls carry a nonzero delay. These are static occurrences, not execution counts. Example: scr0036, statement 1637, `_SHOK(1,3,100,18);`.

## Unverified

[inferred] The WoH.exe update that follows `0x340` is not read. Whether it uses the Switch curve is open.

[inferred] The decoded Switch curve has not been checked against a Switch capture at any script site.
