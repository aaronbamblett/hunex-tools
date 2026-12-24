# XSOF

XSOF turns off skip, auto mode, skip mode and fast forward, and ends a scene seek, with no operands. Scripts use it to return to normal play.

Source spelling: `_XSOF();`.

## Switch build

[code] The Mahoyo Switch build dispatches XSOF at W `0x58084` (`b.eq` to `0x58088`). Its body at W `0x587fc` is not covered by this page.

[knife] Knife's XSOF clears the fast skip, sets the speed back to 1, and clears the auto and skip modes. If a next-scene seek is running, it ends the seek and plays its sound.

[data] Tsukihime's Switch main dispatcher has a site for the code (T `0x772fc`), with the body at T `0x77a80`. The Tsukihime corpus has no uses.

## Steam build

[code] Opcode `0x118` (recipe `_XSOF:0`, no operands, call 280). The handler is at S `0x140109740`.

[code] The handler allocates a 24-byte (0x18) task object with its own vtable. When the script's wait slot is free, it stores the object there. It then returns 1, so the script waits on the task.

[code] The task's update (S `0x140156ec0`) asks an engine state helper (S `0x1400e42d0`) on each pass and keeps waiting while the answer is neither 0 nor 2. On 0 it calls S `0x1400e4520` once, clears a global flag, and finishes.

## Differences

[code] On Steam, XSOF waits on a task object. The Switch build's XSOF does not create a wait, as far as the Switch body shows [inferred].

## Usage

[data] 8 calls in the Mahoyo corpus, two of them right after `_SEFD` and `_MFAD` calls. These are static counts, not execution counts.

## Unverified

[inferred] Which modes the Steam call turns off, and which engine state the helper reports. XSTP, which starts the staff roll, waits on the same kind of task (S `0x140156ec0`), so the helper probably reports whether a screen action is still running.
