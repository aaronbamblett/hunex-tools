# MSTP

MSTP fades the background music (BGM) out over 0.4 seconds and clears the BGM state. Scripts use it to end a track. The statement does not wait.

Source spelling: `_MSTP();`.

## Switch build

[code] The Mahoyo Switch build dispatches MSTP at W `0x57a50`, which branches to `0x58828` for this code. That block calls the sound helper at W `0x3b490` with a type-2 event, then, when the state word at `[x28]` is zero, stops the BGM with the rate constant `0x40855555` (about 4.17 points a frame). That rate gives a 0.4 second fade from full volume [knife]. The second helper at W `0x75d90` is not covered by this page.

[knife] Outside a next-scene seek the BGM fades out at about 4.17 points a frame. During a seek the BGM is cleared without a fade.

[data] Tsukihime's Switch build dispatches the code (T `cmp 0x76ec4`), but no Tsukihime script uses it.

## Steam build

[code] Opcode `0x184` (recipe `_MSTP:0`, no operands, call 388). The handler is at S `0x140107260`.

[code] The handler reads two engine state values at `+0x300` and `+0x308`. It then sets `+0x70` and `+0x74` to 1 and stores the fixed fade time 400 (`0x190`) at `+0x78`, and returns 0. Whichever branch it takes, the fade time is 400. The branch decides whether a first field is set to 1 as well.

[inferred] 400 is the 0.4 second fade in milliseconds, matching the Switch rate.

## Differences

[code] Both builds fade the BGM out over 0.4 seconds with no operands and no wait. The Switch rate constant and the Steam 400 give the same length, but they come from different instructions.

## Usage

[knife] Knife's command table records 5 uses in the Witch corpus. This is a static count, not an execution count.

## Unverified

[inferred] What the Steam engine does with the 400 at `+0x78`, and so whether its fade curve matches the Switch rate. The Switch helper at W `0x75d90` is not yet read through.
