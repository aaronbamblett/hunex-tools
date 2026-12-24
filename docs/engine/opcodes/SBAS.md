# SBAS

SBAS makes one sprite a child of another. The child's position, angle and scale then follow its parent, so moving or rotating the parent moves the child with it. Scripts use it to group pictures, such as a desk, the objects on it and a TV on a stand. A negative parent unbinds the child. Tsukihime's Switch version uses this command. Stock WoH.exe has no SBAS opcode, so a compiled SBAS does nothing useful in an unmodified game (see Steam build).

Source spelling: `_SBAS(14,13)`.

## Operands

| Position | Meaning | Unit or values | Default |
|---|---|---|---|
| 0 | Child slot | slot number; the corpus uses 0 to 39 | 0 |
| 1 | Parent slot | slot number 0 to 39; a negative value, or any value 40 or above, leaves the child unbound | -1 |

## Using it

Example: `_SBAS(14,13);` makes slot 14 follow slot 13.

Traps:

- [code] Switch stores the parent without a slot bounds check on the child (T `0x797b8` to `0x79820`). Keep the child in 0 to 39.
- [code] The call does not wait, yield or play audio. It continues to the next statement at once.
- [code] A link is a reference to the parent slot, not a copy. The child is placed from the parent's current values on each draw.
- [code] Only parents from 0 to 39 bind. A parent of 40 or above is treated as no parent.
- [code] WoH.exe has no SBAS opcode. A compiled SBAS has no effect in an unmodified game.

## Switch build

[code] Dispatch at T `0x797b8` to `0x79820` parses `(child,parent)` with defaults child 0 and parent -1. It stores the parent as a halfword at `+0x93c + child*2` in the saved slot array (`0x7981c`). The handler then continues at T `0x76730`, with no yield, timer, wait or audio call.

[code] Sprite creation copies the parent link from the reference slot to the new slot, and remaps links that pointed at the reference (T `0x60c50`).

[code] A slot's position is computed from its parent's saved values. For a child `c` with a parent `p` from 0 to 39, the x position of `c` is `P_p.x + ` a rotated and scaled offset, where:

- `q_c` is the child's saved position, in the stored scale described below;
- `r_p` is the parent's reduction factor: 1 for selector 0, 1/2 for 1, 1/4 for 2, 1/8 for 3 (the selector is read by T `0x2f1e0`; the choice is at `0x86e40` to `0x86e7c`);
- `d = (r_p·q_c.x − 0.375·K_x(p), r_p·q_c.y − 0.5·K_y(p))`, where the 0.375 and 0.5 are the pivot fractions (T `0x86e24` to `0x86e30`) and `K_x(p)`, `K_y(p)` are the parent's saved pivot floats (`+0x374` and `+0x414` per slot);
- `E_p` is the parent's accumulated axis scale, and `θ_p` its accumulated angle (below).

The offset is scaled by `E_p` and then rotated. With `u = E_p.x · d.x` and `v = E_p.y · d.y`:

- `P_c.x = P_p.x + u·cos θ_p − v·sin θ_p` (T `0x86d60` to `0x86eb0`)
- `P_c.y = P_p.y + u·sin θ_p + v·cos θ_p` (T `0x86ed0` to `0x87020`)

`θ_p` is the stored angle, in hundredths of a degree. [inferred] Stage y grows downwards, so a positive angle turns the child clockwise around its parent.

[code] The axis scale of a slot is the per-mille value of the slot multiplied by its parent's scale and the parent's reduction factor, divided by 1000 at each link. A root slot (no parent from 0 to 39) uses its own value unchanged (T `0x86bc0` to `0x86d54`, with the y scale at `0x86c90`). [inferred] A value of 1000 appears to mean 100 per cent.

[code] The accumulated angle of a slot is its own angle plus the angles of its ancestors. A root returns its own angle (T `0x89cd0` to `0x89d14`). The code multiplies it by pi/180 and divides by -100 before it takes the sine and cosine, so the stored unit is hundredths of a degree (T `0x86e0c` to `0x86e18`).

[code] Positions are stored scaled: `x × 640/1280` and `y × 480/720` (the 720 divisor is at T `0x61a38`). The centre of the screen, (240, 136) in a script, is stored as (120, 90.67).

[code] Switch does not propagate a parent's shake to its children.

### Mahoyo Switch

[data] The Witch build (Mahoyo's Switch version) does not use SBAS in its scripts.

## Steam build

[inferred] Stock WoH.exe has no SBAS opcode and no parent link in its sprite node. The render node (`S 0x140229578`, constructor `S 0x140071df0`) has no parent pointer, and the quad transform (`S 0x1400749e0`) uses only the node's own fields.

[code] hunex-chs compiles this to `0x25C`, which stock WoH.exe does not implement, so the compiled script will not work in an unmodified game.

[code] The placement setter (`S 0x140074710`) stores the authored x and y minus the node rectangle origin and a centre term of one half of the node's size. The getter returns the value minus that half, so the authored placement is the getter's value plus the half term.

[inferred] The native pivot is an integer, while Switch keeps float pivots in its registry. The exact Switch pivot cannot be recovered from the native fields alone.

[data] No SBAS opcode `0x25C` occurs in the 250 successfully dumped Mahoyo CHS files.

## Differences

[code] Switch does not propagate a parent's shake to its children. Stock WoH.exe has no parent link to propagate through.

## Usage

[data] 943 calls in all, 80 of them in `dump/scr0001.txt` to `dump/scr0123.txt`, out of 549 `dump/scr*.txt` files. These are static occurrences, not execution counts.

[data] Example: `dump/scr0003.txt` statement 1565, `_SBAS(14,13);`. Nearby commands are STMA, STCH, SBAS, SNX4 and SOXY.

## Unverified

[knife] Reads a negative parent as unbinding, and a parent at or above the layer count as unbound. The store is traced above; the draw consumer was not traced for these values.

[inferred] Rotation and unequal zoom have not been compared with Switch on the same scene. Clearing a parent, and saving and loading with children bound, have not been compared on both builds.

[inferred] Perspective and camera effects on a child have not been checked.

[inferred] Whether a parent's shake should reach its children is not settled. The Switch build does not do it.

[inferred] Whether the Mahoyo Switch dispatcher has no SBAS case has not been checked with the dispatch method.
