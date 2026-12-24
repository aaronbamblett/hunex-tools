# WTIN

WTIN is a timed wait that the player can click through, and a shorter second time applies in auto or skip mode. Scripts use it to pause for a beat that should not hold up a player who is skipping.

Source spelling: `_WTIN(60000,5000);`.

## Operands

| Position | Meaning | Unit or values | Default |
|---|---|---|---|
| 0 | Normal time | milliseconds [knife] | 0 |
| 1 | Fast time | milliseconds, used in auto or skip mode [knife] | 0 |

## Using it

Example: `_WTIN(60000,5000);` waits for up to 60 seconds in normal play, or 5 seconds in auto or skip mode.

Traps:

- [knife] On Switch the wait takes `ms * 3 / 50` frames, at least 1, which is about 60 frames per second. A time of 0 still waits for one frame.
- [knife] On Switch the wait is clickable: a click ends it early.
- [knife] On Switch the fast time is taken whenever auto mode, skip mode or fast forward is on.
- [code] On Steam the time is clamped at 0 before it is stored in the wait, and the same wait class is built by the WTTM command.

## Switch build

[code] The Mahoyo Switch build dispatches WTIN at W `0x5a4c4` (the code is `TIN`, constant `0x54494e`), which branches to `0x5edb4`. The helpers at W `0x128fe0`, `0x3b490` and `0x36ae0` are on the same dispatch path.

[knife] Knife's Witch path first runs the refresh that the WTTM command also uses, then starts a clickable wait of `max(1, ms * 3 / 50)` frames. The fast time is taken in auto mode, skip mode and fast forward.

[data] Tsukihime's Switch build has no dispatch for the code and no uses.

## Steam build

[code] Opcode `0x111` (recipe `_WTIN:source`, two integer operands, call 273). The handler is at S `0x1401095f0`.

[code] The handler pops two values. The first is the normal time. When any of three engine flags is set, the handler uses the second value (the fast time) instead. It clamps the value at 0 and stores it in a 0x98-byte wait object. The object is built by the same constructor as the WTTM wait, at S `0x1400840f0`.

[code] When the wait slot is free, the handler stores the object there and returns 1, so the script waits. If the slot is taken, it runs an engine call and returns 0.

## Differences

[knife] The Switch frame rule and the clickable behaviour are from knife. The Steam wait object shares its class with WTTM, but the frame rule and the clickable flags are not yet confirmed on Steam.

## Usage

[data] 1 call in the Mahoyo corpus, `_WTIN(60000,5000);`. This is a static count, not an execution count.

## Unverified

[inferred] Whether the Steam wait converts its time with the same `ms * 3 / 50` rule, and whether it is clickable as on Switch. Both depend on the shared wait update at S `0x140084280`, which has not been read through.
