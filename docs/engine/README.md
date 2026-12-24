# How the engine works, and its script commands

This is a reference for people who write, translate or port scripts for the HuneX visual novel engine. It covers three builds: the Switch release of *Tsukihime -A piece of blue glass moon-*, the Switch release of *Witch on the Holy Night* (Mahoyo), and Mahoyo's Steam release (`WoH.exe`).

Start with the short overview below. Then use the [command index](#command-index) to find a command, what it does, and which builds run it.

| Page | What it covers |
|---|---|
| [Easing curves](easing.md) | The numbers that set how a move or fade speeds up and slows down |
| [Command dispatch](dispatch.md) | How the Switch engine finds a command's handler |
| [Image registry](image-registry.md) | The table that gives each image its size and anchor |
| [Animation tables](../formats/animation-table.md) | The keyframes that `STMA` plays |
| [Text and fonts](text-and-fonts.md) | How a script refers to its text, and how glyphs are stored |
| [Translation](translation.md) | Where each kind of player-visible text lives, and which tool edits it |
| [Opcode table](../formats/opcodes.md) | Every opcode number the tools know, and which are in the stock game |

## Overview

### Scripts

A Switch script is text: one statement per command, such as `_STCP(1,1);`. The engine reads it as it runs. A Steam script is compiled: each command becomes numbers pushed on a stack and a call to a numbered opcode. `hunex chs compile` turns the first form into the second (see [the guide](../guides/compile-a-switch-script.md)).

A command that a build does not know is skipped without an error on Switch. On Steam an unknown opcode number has no handler, so a script must not contain one.

### Slots

Every picture on the stage lives in a numbered slot. Switch has 40 slots (0 to 39) and Steam has 64 (0 to 63). [STCH](opcodes/STCH.md) puts an image into a slot. Other commands then move, fade, zoom, rotate, tint or shake that slot. [STCC](opcodes/STCC.md) clears it.

A slot's priority sets the draw order. Higher is in front, and 0 hides the slot [knife].

### Units

| Value | Unit |
|---|---|
| Position | Script units. The screen is 480 by 272 with its centre at (240, 136) [knife], so one unit is 4 pixels at 1920 by 1080. |
| Clip window (`STCH` operands 12 to 16) and `SOXY` offsets | Pixels at 1920 by 1080 |
| Zoom | Thousandths. 1000 is full size. |
| Opacity | 0 to 255 |
| Angle | Hundredths of a degree. 9000 is a quarter turn. |
| Time | Milliseconds. Switch converts most times to frames at 60 per second and drops the fraction. |

### When a change shows

Most commands store a value and return at once, so the script runs on. Only some commands hold the script: [WTTM](opcodes/WTTM.md) and the other waits, [FADS](opcodes/FADS.md), [STCF](opcodes/STCF.md), a message, a choice, and the movie and voice waits. Each command page says whether it waits.

[knife] Moves, fades, zooms and rotations start at once. A new image, a priority, a blend mode, a parent or an `SOXY` offset shows only at the next commit. A commit happens at a `FADS`, or when the engine finishes a run of commands that included `STCH`, `STCC` or `STNS`.

### Variables

Scripts store numbers in `F` variables (local) and `G` variables (kept between scenes). Switch holds them as 16-bit values and Steam as 32-bit ones, so a script that lets a value overflow behaves differently on the two. See [WKST](opcodes/WKST.md).

## How to read a command page

- **Operands** are numbered from 0. The unit and default are given where they are known.
- **Using it** has an example and the things that catch people out.
- **Switch build** and **Steam build** say what the code does, with addresses, for people who want to check it.
- **Unverified** lists what is still open.

Each claim carries a mark that says where it comes from:

| Mark | Meaning |
|---|---|
| `[code]` | Read in the game's executable |
| `[data]` | Counted in the game's files, or seen in a capture of the game |
| `[inferred]` | Reasoned from the above. Check it before you rely on it. |
| `[knife]` | Taken from [knife](https://github.com/AuroraWright/knife), an independent reimplementation of the engine. Its [engine write-up](https://github.com/AuroraWright/knife/blob/main/engine-writeup.md) is the best single description of how the whole engine fits together. |

### Addresses

| Prefix | File |
|---|---|
| `T 0x...` | The Switch *Tsukihime* main module, update 65536, as an offset in the decompressed image |
| `W 0x...` | The Switch *Mahoyo* main module, version 0, as an offset in the decompressed image |
| `S 0x...` | Mahoyo's `WoH.exe` after SteamStub is removed, as a virtual address |
| `H ...` | A recipe or function in this repository's `hunex-chs` crate |

`S` addresses belong to the Steam build that was current until December 2026. Steam updated the game on 23 December 2026, and the addresses have not been checked against the new file. The SHA-256 of the unpacked file they belong to is `59b0acd59b7ad9dd4a09b7b11cfef6ef66939ccc22961dc6b4c2f89fe162b966`.

`raw/*.chs@0x...` is an offset in one of Mahoyo's Steam scripts. `dump/scr*.txt` is a Tsukihime Switch script. "The corpus" means the 549 Tsukihime scripts.

## Command index

"Yes" means that build's engine has a handler for the command. The Steam column gives the opcode that `hunex chs compile` emits:

- a plain number is in the stock game;
- **extension** is a number the stock game does not have, so the script needs an executable patched to add it;
- **none** means the compiler has no direct translation. The command's page says what comes closest.

### Pictures on the stage

| Command | What it does | Tsukihime Switch | Mahoyo Switch | Steam opcode |
|---|---|---|---|---|
| [STCH](opcodes/STCH.md) | Show a picture in a slot, with position, zoom, opacity, priority and clip window | yes | yes | `0x240` |
| [SCH2](opcodes/SCH2.md) | Change the picture in a slot, or make a new slot from an existing one | yes | yes | `0x242` |
| [STCC](opcodes/STCC.md) | Clear one slot or all slots | yes | yes | `0x241` |
| [STCP](opcodes/STCP.md) | Set the draw order | yes | yes | `0x251` |
| [STCL](opcodes/STCL.md) | Move a slot | yes | yes | `0x243`, `0x244` |
| [STZ4](opcodes/STZ4.md) | Zoom a slot | yes | yes | `0x246` |
| [STRT](opcodes/STRT.md) | Rotate a slot | yes | yes | `0x247` |
| [STPV](opcodes/STPV.md) | Set the point a slot turns and zooms around | yes | yes | `0x250` |
| [STGS](opcodes/STGS.md) | Fade a slot | yes | yes | `0x245` |
| [STCF](opcodes/STCF.md) | Wait for a slot's moves, fades or animation to finish | yes | yes | `0x27f` |
| [STBR](opcodes/STBR.md) | Set the blend mode | yes | yes | `0x252` |
| [SBAS](opcodes/SBAS.md) | Make a slot follow a parent slot | yes | no | extension `0x25c` |
| [SOXY](opcodes/SOXY.md) | Nudge a slot's drawn position | yes | yes | `0x259` |
| [SACL](opcodes/SACL.md) | Keep a slot still while the scene shakes, and place it absolutely | yes | yes | `0x25a` |
| [STRR](opcodes/STRR.md) | Rotate a slot's clip window | yes | yes | extension `0x25d` |
| [SNX4](opcodes/SNX4.md) | Set a slot's image variant (Steam) | no | yes | `0x256` |
| [STCG](opcodes/STCG.md) | Mark a CG as seen for the gallery | yes | yes | `0x228` |

### Animation

| Command | What it does | Tsukihime Switch | Mahoyo Switch | Steam opcode |
|---|---|---|---|---|
| [STMA](opcodes/STMA.md) | Play a keyframe animation on a slot | yes | yes | `0x278` |
| [SPMA](opcodes/SPMA.md) | Pause or resume animations | yes | yes | `0x27a` |
| [SGMA](opcodes/SGMA.md) | Copy a slot's current state into an animation keyframe | yes | yes | `0x279` |

### Colour and picture effects

| Command | What it does | Tsukihime Switch | Mahoyo Switch | Steam opcode |
|---|---|---|---|---|
| [STEC](opcodes/STEC.md) | Tint a slot or apply a colour preset | yes | yes | `0x253` |
| [SNX2](opcodes/SNX2.md) | Set a slot's brightness | yes | yes | `0x255` |
| [SNX3](opcodes/SNX3.md) | Set a slot's contrast | yes | yes | `0x254` |
| [STNS](opcodes/STNS.md) | Add film grain to a slot | yes | yes | `0x257` |
| [STRA](opcodes/STRA.md) | Add a heat-haze ripple to a slot | yes | yes | `0x258` |
| [STTR](opcodes/STTR.md) | Give a slot a wipe mask for its next fade | yes | yes | `0x25b` |

### Screen transitions and overlays

| Command | What it does | Tsukihime Switch | Mahoyo Switch | Steam opcode |
|---|---|---|---|---|
| [FADS](opcodes/FADS.md) | Change the scene with a cut, a crossfade or a wipe, and wait for it | yes | yes | `0x200` |
| [FADE](opcodes/FADE.md) | Turn the full-screen wave distortion on or off | yes | yes | none |
| [FCLN](opcodes/FCLN.md) | Start focus lines | yes | yes | `0x3a0` |
| [FCSP](opcodes/FCSP.md) | Stop focus lines | yes | yes | `0x3a1` |
| [FLNT](opcodes/FLNT.md) | Start falling sprites | yes | yes | `0x390` |
| [FLOP](opcodes/FLOP.md) | Start falling sprites, with a choice of look | yes | yes | `0x391` |
| [FLSP](opcodes/FLSP.md) | Stop falling sprites | yes | yes | `0x392` |
| [CKDP](opcodes/CKDP.md) | Show a clock | no | yes | `0x380` |
| [CKTT](opcodes/CKTT.md) | Move the clock's hands to a new time | no | yes | `0x381` |

### Shakes

| Command | What it does | Tsukihime Switch | Mahoyo Switch | Steam opcode |
|---|---|---|---|---|
| [SHOK](opcodes/SHOK.md) | Shake the whole stage | yes | yes | `0x340` |
| [SHAF](opcodes/SHAF.md) | Stop the whole-stage shake | yes | yes | `0x341` |
| [SQK2](opcodes/SQK2.md) | Jitter one slot at random | yes | no | none (closest: `0x270`) |
| [SQS2](opcodes/SQS2.md) | Stop the random jitter | yes | no | none (closest: `0x272`) |
| [SHK2](opcodes/SHK2.md) | Shake one slot in a sine wave | yes | no | none (closest: `0x270`) |
| [SHS2](opcodes/SHS2.md) | Stop the sine shake | yes | no | none (closest: `0x272`) |
| [SSW2](opcodes/SSW2.md) | Sway one slot slowly | yes | no | none (closest: `0x274`) |
| [SSS2](opcodes/SSS2.md) | Stop the sway | yes | no | none (closest: `0x272`) |
| [STQK](opcodes/STQK.md) | Shake one slot (Mahoyo and Steam) | no | yes | `0x270` |
| [STSW](opcodes/STSW.md) | Sway one slot (Mahoyo and Steam) | no | yes | `0x274` |
| [STQS](opcodes/STQS.md) | Stop a slot's shake or sway (Mahoyo and Steam) | no | yes | `0x272` |
| [MSQK](opcodes/MSQK.md) | Shake the message window | yes | no | none |
| [TSQK](opcodes/TSQK.md) | Compiler name for an extension shake; not a script command | no | no | extension `0x273` |

### Text and the message window

| Command | What it does | Tsukihime Switch | Mahoyo Switch | Steam opcode |
|---|---|---|---|---|
| [ZM](opcodes/ZM.md) | Show a line of text and wait for the reader | yes | yes | `0x140` |
| [MSAD](opcodes/MSAD.md) | Add text to the current message | yes | yes | `0x140` |
| [WNTY](opcodes/WNTY.md) | Mark the next message as a new page or a new line | yes | yes | `0x158` |
| [PGST](opcodes/PGST.md) | Record the page number | yes | yes | `0x12a` |
| [CLO2](opcodes/CLO2.md) | Close the window at once | yes | yes | `0x151` |
| [CLO3](opcodes/CLO3.md) | Close the window with a short fade, without waiting | yes | no | none (closest: `0x152`) |
| [CLO4](opcodes/CLO4.md) | Fade the text out over a time | yes | yes | `0x152` |
| [CLO5](opcodes/CLO5.md) | Open the window and fade the text in (Tsukihime) | yes | yes | none (closest: `0x153`) |
| [CLO6](opcodes/CLO6.md) | Open the window and fade the text in (Mahoyo and Steam) | no | yes | `0x153` |
| [ZD](opcodes/ZD.md) | Record a line as read without showing it | yes | yes | none |
| [ZZ](opcodes/ZZ.md) | Label and read-history marker | yes | yes | label only |
| [ZY](opcodes/ZY.md) | Marker after a branch | yes | yes | label only |

### Waits and skipping

| Command | What it does | Tsukihime Switch | Mahoyo Switch | Steam opcode |
|---|---|---|---|---|
| [WTTM](opcodes/WTTM.md) | Wait for a time | yes | yes | `0x110` |
| [WTIN](opcodes/WTIN.md) | Wait for a time the reader can click through | no | yes | `0x111` |
| [RDAS](opcodes/RDAS.md) | Offer to skip a scene the player has finished | yes | no | none |
| [XSOF](opcodes/XSOF.md) | Turn off skip and auto mode | yes | yes | `0x118` |

### Variables and branches

| Command | What it does | Tsukihime Switch | Mahoyo Switch | Steam opcode |
|---|---|---|---|---|
| [WKST](opcodes/WKST.md) | Set a variable | yes | yes | `0xe9` |
| [WKAD](opcodes/WKAD.md) | Add to a variable | yes | yes | `0xeb` |
| [WKOR](opcodes/WKOR.md) | Set bits in a variable | yes | yes | built from `0xea`, `0x26`, `0xe9` |
| [IF__](opcodes/IF__.md) | Compare, and jump when false | yes | yes | `0xea`, `0x30` to `0x35`, `0x19` |
| [IFSC](opcodes/IFSC.md) | Test whether the scene runs from the gallery | yes | yes | `0x130` |
| [IFUR](opcodes/IFUR.md) | Test whether every Q&A ending is complete | yes | no | none |
| [IFLA](opcodes/IFLA.md) | Test the game's language | yes | yes | `0x12f` |
| [IFP4](opcodes/IFP4.md) | Skip a block meant for PS4 | yes | yes | `0x131` |
| [GOTO](opcodes/GOTO.md) | Jump to a label | yes | yes | `0x18` |
| [GOTS](opcodes/GOTS.md) | Jump to one of several labels by number | yes | yes | `0x162` |

### Scenes and endings

| Command | What it does | Tsukihime Switch | Mahoyo Switch | Steam opcode |
|---|---|---|---|---|
| [JUMP](opcodes/JUMP.md) | Go to another scene | yes | yes | `0xf6`, `0xf3` |
| [RTM_](opcodes/RTM_.md) | End the scene and return to the menus | yes | yes | `0xf4` |
| [RTMN](opcodes/RTMN.md) | End the scene and keep the music playing | yes | yes | none |
| [RTM2](opcodes/RTM2.md) | Keep the music through the next scene end | yes | no | extension `0x261` |
| [END_](opcodes/END_.md) | End the script | yes | yes | `0x12c` |
| [NOP_](opcodes/NOP_.md) | Yield until the next pass | yes | yes | none |
| [XSTP](opcodes/XSTP.md) | Start the staff roll | yes | yes | `0x120` |
| [XRSM](opcodes/XRSM.md) | End the staff roll | yes | yes | `0x121` |
| [XSKR](opcodes/XSKR.md) | Let the player skip the staff roll | no | yes | `0x122` |

### Music, sound and voice

| Command | What it does | Tsukihime Switch | Mahoyo Switch | Steam opcode |
|---|---|---|---|---|
| [MPLY](opcodes/MPLY.md) | Play music | yes | yes | `0x180` |
| [MFAD](opcodes/MFAD.md) | Fade out or stop the music | yes | yes | `0x185` |
| [MVOL](opcodes/MVOL.md) | Change the music volume over a time | yes | yes | `0x186` |
| [MSTP](opcodes/MSTP.md) | Fade the music out over 0.4 seconds | yes | yes | `0x184` |
| [SEPL](opcodes/SEPL.md) | Play a sound effect on a channel | yes | yes | `0x190` |
| [SEFD](opcodes/SEFD.md) | Fade out a channel | yes | yes | `0x195` |
| [SEVL](opcodes/SEVL.md) | Change a channel's volume over a time | yes | yes | `0x196` |
| [SESP](opcodes/SESP.md) | Stop one channel or all | yes | yes | `0x194` |
| [SEAC](opcodes/SEAC.md) | Play a sound while ramping its volume and pan | yes | yes | `0x197` |
| [VPLY](opcodes/VPLY.md) | Attach a voice to the next message | yes | yes | `0x1a0` |
| [VPL2](opcodes/VPL2.md) | Play a voice at once | yes | yes | extension `0x25f` |
| [VCWT](opcodes/VCWT.md) | Wait for the voice to end | yes | yes | extension `0x260` |
| [VLOG](opcodes/VLOG.md) | Attach a voice to the message history only | no | yes | `0x1a8` |

### Movies

| Command | What it does | Tsukihime Switch | Mahoyo Switch | Steam opcode |
|---|---|---|---|---|
| [TOMP](opcodes/TOMP.md) | Play a movie | yes | yes | `0x1c0` |
| [TOMW](opcodes/TOMW.md) | Wait for the movie to end | yes | yes | `0x1c1` |

### Choices and menus

| Command | What it does | Tsukihime Switch | Mahoyo Switch | Steam opcode |
|---|---|---|---|---|
| [SELR](opcodes/SELR.md) | Add a row to the next choice | yes | yes | `0x160` |
| [SELD](opcodes/SELD.md) | Show the choice and store the answer | yes | yes | `0x161` |
| [SELS](opcodes/SELS.md) | Ask a yes or no question | yes | no | none |
| [SELA](opcodes/SELA.md) | Offer to save | yes | no | none |
| [SEWI](opcodes/SEWI.md) | Open Mahoyo's chapter picker | no | yes | `0x164` |
| [TTCT](opcodes/TTCT.md) | Open Mahoyo's TeaTime menu | no | yes | `0x13c` |

### Saves and progress

| Command | What it does | Tsukihime Switch | Mahoyo Switch | Steam opcode |
|---|---|---|---|---|
| [ATSV](opcodes/ATSV.md) | Autosave | yes | yes | `0x10e` |
| [RDED](opcodes/RDED.md) | Mark a flowchart node as complete | yes | no | none |
| [RDST](opcodes/RDST.md) | Mark a scene as entered | yes | yes | `0x128` |
| [RTST](opcodes/RTST.md) | Mark a flowchart node as entered in this session | yes | no | none |

### Loading

| Command | What it does | Tsukihime Switch | Mahoyo Switch | Steam opcode |
|---|---|---|---|---|
| [SPRD](opcodes/SPRD.md) | Load a slot's image pieces early | yes | yes | `0x220` |
| [SPFC](opcodes/SPFC.md) | Prepare an image with brightness, contrast and tint | yes | yes | `0x222` |
| [SPRC](opcodes/SPRC.md) | Release prepared images | yes | yes | `0x221` |

### No effect in the Switch games

| Command | What it does | Tsukihime Switch | Mahoyo Switch | Steam opcode |
|---|---|---|---|---|
| [DMMY](opcodes/DMMY.md) | Dummy statement | no | no | none |
| [FANX](opcodes/FANX.md) | Leftover fade spelling | no | no | `0x201` |
| [IFNX](opcodes/IFNX.md) | Leftover branch | no | no | `0x131` |
| [SPAB](opcodes/SPAB.md) | Empty on every build | no | no | `0x223` |
| [SPIA](opcodes/SPIA.md) | Skipped on Switch; stores a value on Steam | no | no | `0x300` |
| [TRPY](opcodes/TRPY.md) | Skipped on Switch; achievement or progress hook on Steam | no | no | `0x138` |
| [WTSV](opcodes/WTSV.md) | Leftover save wait | no | no | none |
