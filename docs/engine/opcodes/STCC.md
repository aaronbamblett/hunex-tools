# STCC

Clears one sprite slot, or all slots at once, removing the sprite's image and resetting its position, scale, opacity, effects and animation. Scripts use it to take a sprite off the stage before a new one is shown in that slot. Steam opcode `0x241` is a stock WoH.exe opcode.

Source spelling: `_STCC(-1)`.

## Operands

- Operand 0 is the slot. It defaults to slot 0. Slots 0 to 39 clear individually. Any negative value clears all 40 slots. Values above 39 return without clearing (`0x61e18–0x61f70`).
- No other operand is read on Switch.

## Using it

Example: `_STCC(2);` clears slot 2. `_STCC(-1);` clears every slot.

- Switch: a value above 39 does nothing (`0x61f70`). Steam does not share this limit: a nonnegative value must be below 64, and values 40 to 63 clear individually there (`0x140101c1f`). [code]
- A negative value is a broadcast. On Switch it clears 40 slots, on Steam 64. A negative clear can therefore affect Steam-only slots 40 to 63. [code]
- The clear does not wait for animation to finish and plays no sound. [code]
- [data] In the corpus, every clear of a clip parent is followed by clears of its children in the same VM burst. See Unverified.

## Switch build

[code] T dispatch `0x78980` calls `0x61de0`. The handler prepares the saved stage snapshot when necessary (`0x61f14–0x61f48`), then resets image id to -1, position, pivot and order to zero, scale to 1000, opacity to 255, region and clip angle, mask, effect and animation state (`0x61fb0–0x620dc`; animation resets `0x62038–0x62054`).

[code] It sets the stage dirty flag and returns 0. The dispatcher resumes at T `0x76730` (`0x61e40`, `0x620f0–0x62110`, `0x78988`). It requests removal or reset of the sprite on the next stage update. It does not wait for animation completion and emits no sound.

[inferred] Visible removal follows from image id -1 and the dirty state, not from a synchronous screen presentation (`0x61fb0`, `0x61e40`).

### Corpus use

[data] Tsukihime: 63,261 total, 9,800 in the early scenes. The most common adjacency is STCC → STCC → STCC (37,798), then fade, clear, fade transitions (6,873). Example: dump/scr0001.txt, statement 19, `_STCC(-1);`, between IF__ and FADS (the screen fade).

## Steam build

[code] Opcode `0x241` → S `0x140101830`, registered at `0x140106765–0x140106773`. The script emits one integer (`_STCC:0`). A negative operand loops over 64 slots (`0x140101891–0x1401018ae`). A nonnegative operand must be below 64 (`0x140101c1f`). The handler replaces slot command state with defaults, marks dirty, create and update flags and, where appropriate, requests animation-resource cleanup (`0x1401019f9–0x140101be7`; individual path `0x140101c77–0x140101cf7`). It returns 0 and posts no completion task (`0x140101bed`).

[data] Mahoyo: 36,437 occurrences. `raw/1_0.chs@0x6a8` clears slot 0 after a fade opcode at `0x690`.

## Differences

[code] Broadcast differs: Switch clears 40 slots, Steam clears 64 (T `0x61f0c`; S `0x1401018ae`). A negative clear can therefore affect Steam-only slots 40 to 63.

### Clip angle

[code] The Switch reset list includes the region and clip angle (`0x61fb0–0x620dc`). The native Steam tail resets mask, effect and animation slot state, and the clip angle is not in that list.

[inferred] A Steam clear therefore leaves a slot's clip angle set unless the reset is added separately. On Switch, slots 40 and above keep their angle, because Switch returns without clearing them.


## Unverified

[inferred] Resource cleanup completion and parent and child placement after a clear are not established by the immediate reset (T `0x62038`; S `0x140101ce3`). Every corpus clear of a clip parent is followed by its children's clears in the same VM burst, so no rendered frame holds the intermediate state. No authored data exists for the Steam-only slots 40 to 63 teardown.

[inferred] Whether a clear of a moving parent with a visible child shows an intermediate frame on either engine is not measured.
