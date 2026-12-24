# MPLY

`_MPLY` starts background music (BGM) from a track id, with optional volume, loop mode, fade-in and a start position. It changes the music of a scene. A new track with a fade-in fades the old track out while the new one rises. Without a fade-in, the new track cuts in. The stock Steam opcode is `0x180`.

Source spelling: `_MPLY(52,,`017:100)`.

## Operands

| Position | Meaning | Allowed values and default |
|---|---|---|
| 0 | Track id | Switch track id, bounded to ids through 131 in its lookup. Steam uses slot numbers: a negative id or one of 66 or more takes the stop path. [code] |
| Tag 017 | Volume | 0 to 100. Default 100. Steam stores the raw value (record `+0x3c` and `+0x50`). [code] |
| Tag 049 | Loop or mode | Default 1. Steam stores the raw value (record `+0x44`). [code] |
| Tag 001 | Fade-in duration | Milliseconds. Default 0. Switch reads it as signed 16-bit. Steam stores the raw value (record `+0x54`), and a positive value starts the track at gain 0. [code] [data] |
| Tag 011 | Secondary duration | Default 0. Knife reads it as the fade-out time of the old track. [code] [knife] Steam uses it as the old track's fade-out time, subject to a floor (see Steam build). |
| Tag 069 | Start position | Sample frame on Switch, read as 32 bits. Default 0. No Mahoyo Switch script uses it. The stock Steam opcode has no start position. [code] [data] |

An untagged positional field, such as the zero in `(15,0,,`017:100)`, is never read by either Switch handler. [code]

## Using it

- [code] A negative track id stops the music on Switch.
- [code] Neither build waits. The track starts or fades in, and the script continues at once. A stream starts a frame after the command, once its first blocks are loaded. [knife]
- [knife] `_MPLY` leaves an already playing track alone. [code] The Switch handler compares the new track with the current one before it starts (T `0x64c70` to `0x64c78`, which branches past the start on a match).
- [code] On Steam, a same-track call rewrites the playing track's record in place (volume, pan, mode, gain and fade). It does not stop the track or write a new record (S `0x140106fcf` to `0x1401070e8`). [inferred] Whether the playing stream follows the rewritten volume is not traced.
- [knife] Only `_MPLY` marks a track as heard for the music gallery.
- [data] 1,171 uses in the corpus, 260 of them early. Tag 069 occurs 131 times, with offsets from 204032 to 11410176.
- [data] In a Switch build run in an emulator, a tag 069 start at sample frame 502272 (10.464 s) of track 8 plays that section.

## Switch build

T addresses are offsets in the Switch module `main.bin`.

[code] Handler T `0x647c0` searches the tags by code: 017 volume (default 100), 049 loop or mode (default 1), 001 fade-in duration, 011 secondary duration, and 069 start frame (default 0). Volume, mode and durations use signed 16-bit conversion. The offset uses the 32-bit reader at `0x55d80` (`0x64a80` to `0x64c44`). The handler is reached from the `PLY` dispatch at `0x77990`.

[code] A negative track stops the music (`0x64ad8` to `0x64b08`). The lookup at `0x6f0` bounds the archive to ids through 131 and reads the table at `0x21812c`.

[code] The current track is consulted before starting (`0x64c70` to `0x64c78`). The mode is sent to `0x9a180`. An immediate start goes to `0x99c90`, and a fade-in start to `0x99ef0`. The remembered volume and track are written to `0x1354e70` and `0x1354e74`. Heard-track bits are set at `0x64d00` to `0x64d2c`.

[code] The handler returns 0 at `0x64d44`. Playback and fades are asynchronous, not waits. Tag 069 reaches the sound SDK as type 2, a raw sample-frame position (T `0xebc54` to `0xebc6c`, `0x120c88` to `0x120cc8`).

### Mahoyo Switch

[code] The Switch build of Witch on the Holy Night dispatches the same code at W `0x58164`, which calls the handler at W `0x45450`. Its volume is stored on a 255 scale (W `0x45734`, conversion `0x4574c` to `0x4576c`). [data] No Witch script uses tag 069.

## Steam build

S addresses are virtual addresses in the stock Steam `WoH.exe`.

[code] Opcode `0x180`, handler at S `0x140106d80`. It pops five values, in this order: the track or slot id (signed), the volume, the mode, the fade-in duration and the secondary duration. The `_MPLY:0` recipe in hunex-chs pushes them so that the defaults are volume 100, mode 1, fade 0 and secondary 0. The handler pops no start position.

[code] Id: a negative id, an id of 66 or more, or a slot whose table entry is null takes the stop path (S `0x140106f51`, `0x140106f5a`, `0x140106f71`). Otherwise the id indexes a 66-entry table of wide-string names at S `0x1405806d0`. For ids 0 to 64 the handler also sets a bit at index id+0x100 in a bit table reached through the state (S `0x140106e2e` to `0x140106e68`).

[code] Fade-out duration. The stop duration is computed as follows: if the fade-in value is below 50, it is 50. Otherwise it is the secondary value when that is above 0, and the fade-in value when it is not (S `0x140106e12` to `0x140106e25`).

[code] Same track. The handler reads the current track entry (a 0x38-byte entry in the state table at `+0x2e8`, at the current index). If the entry is active, its name matches the requested name, and its value at `+0x34` equals the mode, the handler rewrites the current pending record in place: name, volume, pan 64 (`+0x40`), mode, flag `+0x48`, gain, volume copy and fade. It then returns with no stop and no new record (S `0x140106fb2` to `0x140106fd3`, `0x140106fd9` to `0x1401070e8`).

[code] Different track, or no current track. The handler writes the other pending record (the 0xa8-byte table at state `+0x300`, at the index that is not current). It writes the name at `+0x18`, volume at `+0x3c` and `+0x50`, pan 64 at `+0x40`, mode at `+0x44`, flag `+0x48` set to 1, gain at `+0x4c`, and fade at `+0x54`. The flags at `+0x00`, `+0x08` and `+0x10` are set to 1. It then sets the current music index at S `0x1405aaf28` to the new record (S `0x140107202` to `0x140107206`).

[code] The old current record gets the stop: `+0x78` takes the fade-out duration, and `+0x70`, `+0x74` and `+0x00` are set to 1 (S `0x14010720c` to `0x14010721e`). A negative id, an id of 66 or more, or a null name takes this same stop path.

[code] Fade-in: a track with a positive fade starts at gain 0 (`+0x4c` is 0 when the fade is above 0; S `0x1401071e8` to `0x1401071f6`). The bank A gain wrapper then ramps it to the play volume. [inferred] The bank A gain ramp is not traced here.

[code] The handler returns 0 on every path (S `0x140107224`), so MPLY never waits.

[data] Mahoyo has 325 calls to `0x180`. `raw/1_0.chs@0xa54` uses slot 20, volume 100, mode 1 and both durations 0.

## Differences

[code] Switch track ids and Steam slot numbers are different domains. A Switch id cannot be passed to Steam unchanged.

[code] The hunex-chs compiler accepts a start offset only from 0 to 0x1fffffff, and rejects negative or duplicate offsets (H `compile.rs:1096`). Switch reads the offset as 32 bits (T `0x64c18`). Steam has no start offset at all: its handler pops none, so tag 069 cannot be honoured on Steam.

[code] Switch's fade-in keeps the volume in the channel record and passes the fade length to the stream start (T `0x99ef0`, `0x99fe4` to `0xeba48`). Steam uses a separate fade-in gain ramp (see Steam build). [inferred] The SDK start fade multiplies the volume.

[code] Neither command is a playback barrier (T `0x64d44`; S `0x140107224`).

[code] Steam's same-track call rewrites the playing record in place. Switch's compares the new track with the current one and branches past the start (see Using it). Both leave the track running.

## Unverified

- [inferred] Same-track starts with a start offset are a Switch-only question, because Steam has no start offset.
- [inferred] Out-of-stream seeks (a start offset beyond the end of the track) are not checked on Switch.
- [inferred] The Steam fade-in envelope has not been compared with a Switch build.
- [inferred] Whether a Steam same-track rewrite changes the sound already playing is not traced beyond the record write.
- [knife] Knife's BGM volume is mapped through a curve (a quadratic ease, then a 100-point table). Our trace reads the Switch output as linear in percent (see MVOL). The two readings are open.
