# Translating a HuneX game

This page is a map for translators. It lists each kind of text the player sees in the HuneX games, where that text is stored on the Steam and Switch builds, which tool or guide in this repository edits it, and what cannot be edited yet. The text path itself, including ids and glyph tables, is on the [text and fonts](text-and-fonts.md) page.

Addresses are virtual addresses: S for the Steam executable (the Steam release of Witch on the Holy Night, `WoH.exe`), T for the Tsukihime Switch update main module, and W for the Witch Switch main module v0.

Related: [text and fonts](text-and-fonts.md), [opcode index](README.md), [command reference](../cli.md), [ctd format](../formats/ctd-format.md), [HFA format](../formats/hfa-format.md), [CompressedBG format](../formats/cbg-format.md), [MZP image format](../formats/mzp-image-format.md).

## Where to start

Replace a language that the Steam build already has. It ships Japanese, English, Simplified Chinese, Traditional Chinese and Korean, and each has its own text, fonts and images [data]. If your language uses Latin letters, replace English.

## Rules that apply to every translation

- Keep the same number of lines in every text table. Each reference names a line by its position, so an inserted or deleted line moves every later id [data].
- A line may change length [data].
- Keep the markup exactly as it is: `^`, `|`, and `@` codes pass through unchanged [data]. Their meanings are on the text and fonts page.
- Keep the end codes `@n` and `@e`. They decide whether a message waits for a click or the voice [knife].
- Do not put a carriage return or line feed inside a line. Export escapes backslash, tab, carriage return and line feed as `\\`, `\t`, `\r` and `\n` [data].
- On the Steam build, every character needs a glyph in the tables of the language you replace. You can add glyphs: see [Adding a glyph](text-and-fonts.md#adding-a-glyph) [data, seen in game].
- If your language has accented letters, read [Accented letters and line breaks](text-and-fonts.md#accented-letters-and-line-breaks) before you start.
- The text has no speaker names [data]. To see who is talking, look at the script: the [VPLY](opcodes/VPLY.md) before a message names a voice file, and its first three characters are the speaker's code [code].

## Steam build: where each kind of text lives

Steam text is in `data00200.hfa`, glyphs are in `data00100.hfa`, and images are in `data00000.hfa` [data].

| Kind of text | Stored in | Edited with | Cannot be edited yet |
|---|---|---|---|
| Dialogue and narration | `data00200.hfa`, `script_text_<en,ja,ko,zc,zt>.ctd` [data] | `hunex hfa unpack`, `hunex ctd export`, `hunex ctd import`, `hunex hfa pack --base`; [text-editing guide](../guides/editing-text.md) | No line length limit is published. |
| Choice options | Script text, referenced by `_SELR` ids [data] | As for dialogue | Option length limits are not known [data] |
| Glyphs for every language | `data00100.hfa`: `Font*.ccit` tables and `FONT_*.mzp` atlases [data] | `hunex font export`, `font import`, `font render`, `image to-png`, `image from-png --like`; [font-editing guide](../guides/editing-fonts.md) | No command reports missing glyphs or free atlas cells |
| Title, menu, config, save, music room and archive art with text | `*_<lang>.cbg` and `txtwindow*_<lang>.mzp` in `data00000.hfa`, about 90 per language [data] | `hunex cbg to-png`, `cbg from-png --like`, `image to-png`, `image from-png --like`; [image-editing guide](../guides/editing-images.md) | No tool lists the text in an image or maps a sheet cell to its label. The title cell rectangles are not located [data] |
| System and config messages | A resource of type `TEXT`, id 5, in `WoH.exe`. It is a LenZu blob holding a UTF-8 CSV of 380 rows, with a key column and one column per language [code, data] | `hunex lenzu decompress`, then edit the CSV, then `hunex lenzu compress` [data] | No command writes the blob back into the executable. Whether the executable accepts a changed size or a sixth column is not verified [data] |
| Movies with text: opening, phase titles, credits | Movie files, one per language, picked by the language number [inferred] | None in `hunex-tools` | No tool reads or writes movies [data] |
| Voice | `.hw` voice files in `data04000.hfa`, reported by the community [inferred] | `hunex hw unwrap`, `hunex hw wrap`; [hw format](../formats/hw-format.md) | Voices are language-neutral [inferred] |

Developer diagnostics are also in the executable. One is a UTF-16 message that names a missing image file, at S `0x140280f50`, used from S `0x140100ae1` [code]. Players do not see these.

## Switch build: where each kind of text lives

Switch text is in `script_text.mrg`, scripts are in `allscr.mrg`, and UI text is in the textures and system files of `w_allui.mrg` [data]. The Switch sets are read with `hunex mrg` [data].

| Kind of text | Stored in | Edited with | Cannot be edited yet |
|---|---|---|---|
| Dialogue and narration | `script_text.mrg`, five language pairs of one line per id [data] | `hunex switch-text export`, `hunex switch-text import --base`, with `--pair` (default 1, English); [Switch files guide](../guides/switch-files.md) | Which pair the engine loads is not established. Witch uses the same layout with 24,134 lines per pair [data] |
| Scripts that hold the ids and scene state | `allscr.mrg`, scenes `scr0000` onward, with `nam.bin` as the scene name table [data] | `hunex switch-script dump`, edit, `hunex switch-script pack --base`; [compile a Switch script](../guides/compile-a-switch-script.md) | No tool maps the state of a scene through its statements [data] |
| Title and UI text | Textures such as `TITLE_PARTS_<LANG>` in `w_allui.mrg`, 15 per language [data] | `hunex mrg unpack` and `hunex nx to-png` to read them | No command writes Switch textures [data] |
| System messages | `SYSMES_TEXT_ML.DAT` in `w_allui.mrg`, entry 41, with four languages of 1,499 strings each [data] | `hunex mrg unpack` to read the file | No tool parses or writes the `.DAT` file [data] |
| Voice | Nintendo Opus files in the `stream/` folder [knife] | `hunex nopus to-ogg` and `hunex nopus from-ogg` | Voices are language-neutral, so translation does not need them [inferred] |
| Glyphs | TTF and OTF fonts and a BFFNT bitmap font in the game data [knife] | None | No tool reads or writes these fonts [data] |
| Movies | MP4 files in `movie/`, one copy per language in the Witch build [knife] | None | No tool reads or writes movies [data] |

## Differences between the builds

- Steam system text is inside the executable as a resource. Switch system text is a separate `.DAT` file [code, data].
- Steam glyphs come from tables that can be edited with the tools above. Switch fonts are font files that no tool edits [data].
- Steam UI images are per language (`*_<lang>.cbg`). The Switch UI uses textures per language inside `w_allui.mrg` [data].
- Both builds share the same text line format and the same id rules [data].

## Fit and line length

- No line length limit is published for either build. Any number would be a guess [data].
- On the Steam build the message box width has not been measured. A limit can be worked out from the box width and the glyph widths once the box width is known [inferred].
- The Switch builds break English lines at the width of the message box, not by a character count [knife].
- Choice option length limits are not known for either build [data].

## What has been checked

Checks on files are marked [data]. Checks made in the running game also say "seen in game".

- Steam text: an edited line of a different length was seen in game, both as a literal entry and as a compressed entry [data, seen in game]. An unchanged text file produces no output file, because `hfa pack --base` keeps untouched entries byte for byte [data].
- Steam glyph tables: all 20 tables rebuild byte for byte from their parsed form, and the atlas round trip is exact [data]. An edited atlas glyph and the accented glyphs of the shipped English table displayed in the Steam release of Witch on the Holy Night [data, seen in game]. Glyphs added to the end of the English regular table displayed too, in a modified copy of the game [data, seen in game].
- Steam images: `from-png --like` returns the original container byte for byte when the PNG is unchanged [data]. A repainted title logo with alpha displayed correctly [data, seen in game].
- Steam archives: `hfa pack --base` rebuilt five archives with changed entry sizes, and the game ran them [data, seen in game]. Pack writes a whole archive. No command splices one entry in place [data].
- Switch text: exporting the Tsukihime English pair and importing it back reproduces `script_text.mrg` byte for byte [data]. This has not been tried in a running Switch game [data].
- Switch scripts: `switch-script pack --base` keeps every unchanged stream from the original and encodes only the changed script [data].
- Steam scripts: a recompressed `.chs` and a script compiled from Switch text ran in game [data, seen in game].

## Scene state a translation must respect

- The five characters after each `_ZM` are a read key. They track which messages the player has read [code]. Keep them exactly as written [inferred]. See the [ZM](opcodes/ZM.md) page.
- The script's text ids, read keys and page state are described on the [text and fonts](text-and-fonts.md) page, with the F variables that hold page state.
- Scene names on Steam are script names such as `1_0.chs` and `START_SCRIPT`. On Switch they are numbered from `scr0000`, paired with names in `nam.bin`; Tsukihime has 549 [data].

## Open questions

- How wide can an English line be on the Steam build before it wraps, in pixels?
- Does the executable accept a changed `TEXT` 5 resource? Community reports say tooltips and scene titles are stored in the executable too, and that a hook on the resource functions can replace them ([Beast's Lair thread 9708](https://forums.nrvnqsr.com/showthread.php/9708-Mahoutsukai-no-Yoru-HD-PC-file-format-deciphering)) [inferred].
- Which Switch text pair does the engine load for each console language?
- Which sheet cell holds each label in the title and menu images?
- Can a new language be added beside the five that ship? The Korean update changed the executable as well as the archives, so new files alone are probably not enough [inferred].
