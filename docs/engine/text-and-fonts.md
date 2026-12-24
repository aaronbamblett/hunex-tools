# Text and fonts

This page explains how a HuneX script points at its text, where the text and glyph tables are stored on the Switch and Steam builds, and how the engine draws each glyph. A translator uses it to keep script ids valid, to find which characters need glyphs, and to see what the game can and cannot show. Layouts of the files are in the format notes, linked below.

Here "Steam" means the Steam release of Witch on the Holy Night, whose executable is `WoH.exe`. "Switch" means the Switch builds of Tsukihime and Witch on the Holy Night. Addresses are virtual addresses: S for the Steam executable, T for the Tsukihime Switch update main module, and W for the Witch Switch main module v0.

Related: [translation](translation.md), [opcode index](README.md), [ctd format](../formats/ctd-format.md), [Switch script text format](../formats/switch-script-text.md), [glyph table format](../formats/ccit-format.md), [LenZu format](../formats/lenzu-format.md), [HFA format](../formats/hfa-format.md), [command reference](../cli.md).

## How a script refers to text

- A script holds no text. A message is a `_ZM` statement with a five-character read key and a text id, for example `_ZM07c01($001868);` [data]. The id is `$` followed by exactly six decimal digits. It is the zero-based line index in the text table of the language in use [data].
- The five characters after `_ZM` are a read key, not a line number. They give a three-digit group and a two-digit position, which the Switch engine uses to track which messages have been read [code]. Keep them exactly as they are in a translation [inferred].
- The full read and skip rules are on the [ZM](opcodes/ZM.md) page.
- Several ids can be joined with `^` in one reference. The engine puts a line feed between them [data].
- A suffix after an id, such as `@n` or `@k@e`, stays part of the string in the script. It is not text [data]. Its meaning in the engine is in the markup section below [knife].
- `_ZD` records use the same kind of id and enter the same dispatch as `_ZM`. They do not show text [code]. See [ZD](opcodes/ZD.md).
- `_ZZ` and `_ZY` define labels and carry no text [knife].
- A choice option is `_SELR(value,$text[,lock])`. Its text is an id in the same table [data]. On the Switch the option is stored in a halfword row table at T `0x796dc` [code]. On Steam the command is opcode `0x160`, registered with handler S `0x140049a40` [code]. See [SELR](opcodes/SELR.md).
- The Steam message opcode is `0x140`, with handler S `0x14010a170` [code].
- Voice lines are not in the text table. A `_VPLY(<label>,<id>)` statement before the message names the voice file, and the message consumes the voice that was staged for it [inferred from script shape and the [VPLY](opcodes/VPLY.md) page].

Ids are positions, not keys. Inserting a line shifts every later id, so a translation must keep the same number of lines [data].

## Switch build: text tables

`script_text.mrg` is an MZP container with ten entries in five language pairs. Entry `2p` is the offset table for pair `p`, and entry `2p + 1` is its text [data]. Each offset table is a flat list of big-endian 32-bit values. Each text block is UTF-8, one line per id, with CRLF after each line [data].

- Pair 0 is Japanese and pair 1 is English. Pairs 2 and 3 are Chinese. Pair 4 is a null language where every line is a full-width space [data].
- Tsukihime has 43,969 lines in each pair. Witch on the Holy Night has 24,134 lines in each pair [data].
- The Tsukihime update replaces both `allscr.mrg` and `script_text.mrg`, so use the update's files, not the base game's [data].
- `hunex switch-text export` writes one line per id. Its default is pair 1, English. `hunex switch-text import` replaces one pair, keeps the other pairs from the `--base` container, and needs the same number of lines [data]. Exporting the Tsukihime English pair and importing it back reproduces `script_text.mrg` byte for byte [data]. This has not been tried in a running Switch game.
- Which pair the Switch engine loads is not established. An emulator test that replaced the pair had no visible effect, so the result was inconclusive [data].

Fonts on the Switch are not glyph tables. Each text style uses its own font file, such as a story font, an interface font and a speech bubble font. The Witch build keeps one folder of fonts per language [knife]. Special dash and box glyphs come from a separate bitmap font [knife]. The shared system font is not in the game data and has to be dumped from the console firmware [knife]. No `hunex-tools` command reads or writes these fonts [data].

## Steam build: text tables and glyphs

`data00200.hfa` has five entries: `script_text_en.ctd`, `script_text_ja.ctd`, `script_text_ko.ctd`, `script_text_zc.ctd` and `script_text_zt.ctd` [data]. The Korean one arrived with the update of 2026-12-23. Each is a LenZu stream of a UTF-8 body. The body has no header and no index. It is one line per id, each line followed by CRLF [data]. The shipped English table has 24,134 lines, and the scripts refer to 23,879 distinct ids [data].

- The language in use is a number at S `0x1402df5b8`: 0 Japanese, 1 English, 2 Simplified Chinese, 3 Traditional Chinese [code]. With no save data the game started with 1 [data, seen in game].
- Korean is probably number 4. The glyph tables number it 04, and the game's message file lists the languages in the order Japanese, English, Simplified Chinese, Traditional Chinese, Korean [inferred].
- `hunex ctd export` writes one line per id, with `\\`, `\t`, `\r` and `\n` escaped [data]. `hunex ctd import` checks that the ids run in order from `$000000` and writes the LenZu stream [data]. See the [text-editing guide](../guides/editing-text.md).
- A `.ctd` line may not contain a CR or an LF. Both are rejected on import [data].

### Glyph tables and atlases

The Steam engine draws text from `.ccit` glyph tables and `FONT_*.mzp` atlas pages, not from a system font. They sit in `data00100.hfa`, which has 20 tables, four for each language, and their atlases [data]. The [font-editing guide](../guides/editing-fonts.md) explains the file names. Each table is a LenZu stream.

- A table maps a glyph code to an index. The code is the character's UTF-8 bytes read as one big-endian integer [data].
- A page holds 98 glyphs in a grid of 7 rows and 14 columns. Each cell is 73 pixels square. For index `n`, the page is `n / 98`, the column is `n % 14` and the row is `(n % 98) / 14` [data]. This grid was seen in game [data].
- A glyph moves the pen on by its stored width less about 8.5 cell pixels, so text is proportional [data, seen in game]. The stored x value is not used by the engine [data].
- A character that no table of its language holds does not render. `hunex font render` skips it and prints a message [data]. The in-game result of a missing glyph has not been observed [data].
- The index must run from 0 to N-1 with no repeats, and the table must be sorted by code [data]. `hunex font export` writes one row per glyph, and `hunex font import` rebuilds the table from that file [data]. See the [font-editing guide](../guides/editing-fonts.md).
- English story text draws with the table `Font010000.ccit`, and English italics with `Font010100.ccit` [data, seen in game]. The atlases are `FONT_en_H00` and `FONT_en_H01` for the regular style, and `FONT_en_italic_00` for italics [data]. An atlas can be exported to PNG and rebuilt with `hunex image from-png --like`.

### Accented letters and line breaks

Earlier translators report a trap: the Steam engine keeps a word whole only when its letters are single-byte characters, so a word with an accented letter can be split across two lines. The French patch works around it by giving its accented letters unused single-byte codes in the glyph table, and using those codes in the text. This comes from [Beast's Lair thread 9708](https://forums.nrvnqsr.com/showthread.php/9708-Mahoutsukai-no-Yoru-HD-PC-file-format-deciphering), which also covers the archives and image formats. We have not tested it. [inferred]

### Adding a glyph

Adding glyphs works: characters added to the end of the English regular table, with their atlas cells drawn in, displayed in a modified copy of the Steam game [data, seen in game]. Adding to the italic table has not been checked in game. No `hunex` command reports which characters a text needs or which atlas cells are free, so these steps are done by hand.

1. Find the characters the translated text uses that no table holds. `hunex font render` shows them as skipped.
2. Choose a free index. The next index N is the simplest, because the indices must stay dense from 0 to N-1 [data].
3. Find a blank cell for that index in an atlas page. Draw the letter in the cell in the top half of the page, and its outline in the matching cell in the bottom half [data]. Keep both inside the cell. Then rebuild the page with `hunex image from-png --like`.
4. Add a row for the new character to the table export, and import the table again. Store a width about 8.5 pixels more than the space the letter should take up [data].

Every table the text can reach needs the character. For English that is the regular and the italic table.

## Differences

- Both generations use the same line format: UTF-8, one line per id, CRLF ends. The Switch keeps five language pairs in one container. The Steam build keeps five language entries in one archive [data].
- The Steam English table and the Witch Switch pairs both have 24,134 lines [data].
- The Switch build draws glyphs from fonts. The Steam build draws them from glyph tables, so an added character needs a glyph cell as well as a text line [data].
- The Steam system and config messages are not in the text tables. They are in a resource inside the executable. See the [translation page](translation.md) [code].
- The Switch builds break English lines at the box width, not at a character count [knife]. The Steam engine also wraps by measured width [code].

## Line content and markup

In the English tables of both games [data]:

- Spoken lines are in straight double quotes, and narration begins with two spaces.
- No speaker name appears in the text. The voice file named by the [VPLY](opcodes/VPLY.md) before a message starts with a three-character speaker code, which tells you who is talking [code].
- A line break inside a line is `^`.
- `<base|reading>` is ruby: a small reading drawn above the base. A plain `<` or `>` in Steam text is read as the start of a tag, and an unknown tag is dropped [code].
- In English text two spaces in a row are kept. Japanese and Chinese text turns them into one full-width space [knife].

### Codes that start with `@`

| Code | Switch (Tsukihime) | Steam |
|---|---|---|
| `@i` | Italic on [code] | Italic on [code] |
| `@r` | Italic off [code] | Resets the style [code] |
| `@x` | Continues the previous message's line [knife] | Has a handler of its own; read as the same meaning [inferred] |
| `@k` | At the end of a message, joins it to the next [knife] | Accepted at the end of a message [code] |
| `@n` | At the end of a message, goes on without a click [knife] | Not checked |
| `@e` | At the end of a message, goes on when the voice ends [knife] | Not checked |
| `@g` | Second font until `@h` or the end of the message [code] | Not known; prints as text [code] |
| `@h` | Back to the first font [code] | Not known; prints as text [code] |
| `@z` | Not used in Tsukihime [knife] | Second font (`<fn1>`) [code] |
| `@b` | Changes the spacing between letters [code] | Not known; prints as text [code] |
| `@t` | Splits a line in two parts that type out together [code] | Not known; prints as text [code] |
| `@o` | Ignored [code] | Turns off automatic line breaks (`<alb0>`) [code] |
| `@c` and a digit | Not checked | `@c1` to `@c4` set the text colour, `@c5` to `@c9` the outline colour, and `@c0` goes back to white text with a black outline [code] |
| `@a1`, `@a2` | Not checked | Known to the engine; effect not traced [code] |

The Steam engine turns each code it knows into a tag in angle brackets before it draws the line (S `0x140136f6b` to `0x14013721f`). It knows `i`, `c`, `z`, `a`, `r`, `x` and `o`. It copies any other `@` code to the screen as it stands, so take unknown codes out of text you move from Switch to Steam [code].

### Icon tags

Tsukihime's text has icon names in square brackets: `[heart]` and `[heart2]` (hearts), `[star2]` (a star), `[onpu]` (a music note), and runs of `[ber00]` or `[zap00]`, which draw a jagged bar over censored words [data]. The Switch engine draws the first four from the icon font `exfont_nx01.bffnt` [code]. Mahoyo does not read these tags, so they stay as text there [knife].

## Typing and pages

The following is from the Switch engine [knife]:

- Text types out one character after another. The default is 35 ms a character for unread text and 15 ms a character for read text. Either can be set to instant.
- Witch on the Holy Night has one speed slider from 0 to 255. The default of 127 is about 30.5 ms a character, and 255 is instant.
- Tsukihime is a page novel. Its script sets page mode on, and then the engine stacks messages on one screen until the script starts a new page. Earlier messages on a page dim after the next message starts. [knife]
- The script counts messages on a page in F823 [knife]. A message with F823 at 1 or lower starts a fresh page (F823 is read at T `0x7e6c4`) [code].
- `PGST` stores the page id in F1122. A save made inside a page resumes at that page's first message [knife]. `WNTY` stores the window style in F1105 (F1105 is read at T `0x39f60`) [knife] [code].
- F1103 hides the text until the next message. `CLO2`, `CLO3`, `FADS` and choices set it (F1103 is used at T `0x80664`) [knife] [code].
- The backlog and rewind use a ring of 800 entries [knife].

Script variables F0 to F1122 are 16-bit words in one array at T `0x1251b5a`, so F823 is at offset `0x66e`, F1103 at `0x89e` and F1105 at `0x8a2` [code].

## Open questions

- How wide is the message box for English lines on Steam, in pixels? Test a long line in the game.
- What does the game draw for a character with no glyph? Add the glyph and avoid the question.
- Which Switch text pair does the engine load for each console language?
- Does the Steam engine accept a `.ctd` with a different line count?
