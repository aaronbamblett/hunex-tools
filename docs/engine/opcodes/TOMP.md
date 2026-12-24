# TOMP

`_TOMP` starts a movie. On Switch the row number picks the movie. The script goes on while the movie is set up, so the commands after `_TOMP` can run before the movie ends. Use `_TOMW` to wait for the end.

The stock Steam opcode is `0x1c0`. It takes no row and plays only the opening movie, so a script that asks for another movie needs a patched executable.

Source spelling: `_TOMP(4)`.

## Operands

| Position | Meaning | Allowed values and default |
|---|---|---|
| 0 | Movie row | Switch: an index into the movie table of 134 rows (T `0x357868`, 0x30-byte records, filename pointer at `+8`, ending with a -1 sentinel). Default 0 when the operand is absent. [code] |

## Using it

- [code] On Switch, `_TOMP` returns once the movie is set up, not when it ends. Commands that follow can run before the movie finishes. Use `_TOMW` to wait for the end.
- [knife] A row with no movie name plays nothing.
- [knife] A movie in the gallery list (rows 4, 5, 6, 35, 36 and 37) sets a gallery flag when it ends. Such a movie can be skipped only after it has been watched. Other movies can be skipped.
- [code] Row 7 plays nothing while the seek flag at T `0xe05e58` is nonzero, and the script does not wait. [knife] That flag is the next-scene seek, so row 7 does not play during a seek.
- [code] Any other row clears the flag at T `0xe05e58`, which ends a seek. [knife] This also clears the fast skip.
- [code] `_TOMP` sets F1103 to 1. F1103 is at offset `+0x89e` from the script-variable base, and a modder can read it from a script.
- [data] 48 uses in the corpus, 16 of them early. Example: `dump/scr0002.txt:1`, statement 83, `_TOMP(4);`. It follows fade and timer setup, and precedes a timer, sprite creation, `_FANX` and `_TOMW` at statement 87. Those commands in between make the asynchronous timing matter.
- [data] Operands in the corpus are rows 4 to 45, all of them inside the 134-row table.

## Switch build

T addresses are offsets in the Switch module `main.bin`.

[code] Dispatch at T `0x7705c` to `0x77068` leads to `0x77784`, which checks the execution byte at `0x1354e50` and calls `0x6ea60`. The handler yields when that helper returns nonzero.

[code] The helper parses operand 0. The default is 0 when the operand is absent. It then clears the seek flag at `0xe05e58` and sets F1103 to 1 (`0x6ea60` to `0x6eb38`). The parsed value 7 has an extra gate at `0x6eaa0` to `0x6eab8`, which is where row 7 returns during a seek without submitting.

[code] Movie selection uses the row number as an index into the table at T `0x357868`. Playback resolves language variants at `0x41440` to `0x414c0`.

[inferred] `_TOMP` submits the movie and yields for setup. Authored script execution can continue before the movie completes. `_TOMW` is the explicit completion barrier, so a setup yield must not be read as a wait for the whole movie (T `0x77798`, `0x7c358`).

### Mahoyo Switch

[code] The Switch build of Witch on the Holy Night has no row operand. Its inline `_TOMP` calls the movie routine with fixed arguments (`0`, `0`, `2`, `1`, `0`, `0`) at W `0x5eed0` to `0x5eee8`, so it always plays the same movie. The handler is not traced beyond that call.

## Steam build

S addresses are virtual addresses in the stock Steam `WoH.exe`.

[code] Opcode `0x1c0`, handler at S `0x140106ab0`. It takes no row operand. It clears the previous movie handle state (`0x140106ae4` to `0x140106b10`), selects one of four language-specific opening filenames (`0x140106b6a` to `0x140106b9a`), creates a task (vtable `0x140284088`) attached to `VM+0x24e8`, and returns 1 (`0x140106c6e` to `0x140106c7d`). The hunex-chs recipe `_TOMP:source` calls this opcode with no operands.

[code] The task's update at S `0x140156970` opens the movie through `0x1400ef960`. The player object at `0x140596f78` has a state word at `+0x7c`. [inferred] The states are: 1 ready, 2 open pending, 3 started, 4 paused, 5 stopped, 6 closing. The task stays pending while the state is 2 (`0x140156a8f` to `0x140156aaa`). The state is set to 3 right after the session's Start call (`0x14013d1fe` to `0x14013d207`), so the task ends and the script goes on while playback runs. The close path sets 6 (`0x14013caf5`). Abort cleanup calls `0x1400efc70` and clears the handle and control globals (`0x140156aac` to `0x140156adf`).

[data] Mahoyo has one `0x1c0` call, at `raw/opening.chs@0x2b8`, after a timer. Mahoyo has zero `0x1c2` calls.

[inferred] hunex-chs compiles the integer form of `_TOMP` to the row followed by `0x1c2`. Stock `WoH.exe` does not implement `0x1c2`, so the compiled script will not work in an unmodified game.

## Differences

[code] On Steam, `_TOMP` waits while the movie is opening and then lets the script go on. Switch's `_TOMP` only submits the movie and yields for setup, and `_TOMW` is the separate barrier.

[knife] Row 7 is special on Switch: it does not play during a next-scene seek (see Using it).

## Usage

[data] 48 uses in total, 16 of them early. See Using it for the example.

## Unverified

- [inferred] Abort input, BGM interaction and audio overlap with the movie have not been compared with a Switch build run in an emulator. A check would log the command timestamps, the player state and the audio on both builds, from `_TOMP` through `_TOMW`.
