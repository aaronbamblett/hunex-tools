# TTCT

TTCT opens the TeaTime menu, with four buttons on the right: archive, save, title and next episode. Scripts use it at the end of a TeaTime episode, and the script waits until the player picks a button.

Source spelling: `_TTCT(1);`.

## Operand

One integer, the episode number. Knife reads it to choose the button set and whether the archive popup appears. The corpus uses the values 1 to 13, once each in the episode scripts. [data]

## Using it

Example: `_TTCT(1);` opens the menu for episode 1, with the button set knife assigns to that number.

Traps:

- [knife] The script waits for the menu. Nothing after TTCT runs until a button is chosen.
- [knife] A running next-scene seek ends when TTCT runs, and fast forward and auto or skip modes are turned off.
- [knife] Next episode carries the script on. Title and archive end the story, and the rewind button steps back.
- [data] Tsukihime's Switch build has no dispatch for TTCT, so a script that calls it there gets no menu.

## Switch build

[code] The Mahoyo Switch build dispatches TTCT at W `0x57c20` (the code is `TCT`, constant `0x544354`). Its match branches to `0x5ed98`, whose body is not covered by this page.

[knife] Knife implements the menu only for Witch on the Holy Night. Its handler sets the menu's button set from the number and clears the seek and skip modes.

[data] Tsukihime's Switch build has no dispatch for the code and no uses.

## Steam build

[code] Opcode `0x13c` (recipe `_TTCT:source`, one integer operand, call 316). The handler is at S `0x140109cc0`.

[code] The handler pops one value, the episode number. It calls an engine helper, clears a global flag, and allocates a 0x48-byte task object. It stores the object in the script's wait slot when that slot is free, and returns 1. So the script waits until the task finishes.

[code] The task's vtable is at S `0x1402840f8`. Its slots point to a destructor at S `0x140156c80`, a routine at S `0x14007ed60`, a routine at S `0x140156d20`, a routine at S `0x140156e30` that calls an engine helper and compares its result, and a stub at S `0x140009c00` that returns 0.

## Differences

[inferred] Both builds take one episode number and open a menu that the script waits on. The Steam menu is a task object, whereas the Switch menu is a Witch-only handler.

## Usage

[data] 13 calls in the Mahoyo corpus, each with a different value from 1 to 13. `_TTCT(1);` and `_TTCT(2);` each follow a `_WNTY(0);` call. These are static counts, not execution counts.

## Unverified

[inferred] Which task slot the engine calls each frame, and so when the Steam wait ends and what button results it produces. The Steam menu's buttons have not been matched to the four on the Switch build.
