# Changelog

## 0.3.0

- New [engine reference](docs/engine/README.md). It covers 118 script commands, one page each: what the command does, its operands, and how it behaves in Tsukihime on Switch, Mahoyo on Switch and Mahoyo on Steam. Each claim is marked as read from code, read from game data, inferred, or taken from the knife engine.
- New engine notes on [script dispatch](docs/engine/dispatch.md), [text and fonts](docs/engine/text-and-fonts.md), [easing curves](docs/engine/easing.md) and the [image registry](docs/engine/image-registry.md), and a [map for translators](docs/engine/translation.md).
- New format note on [animation tables](docs/formats/animation-table.md), and texture format codes in the [Switch textures](docs/formats/switch-textures.md) note.
- Fix ordered comparison opcodes (lt/le/gt/ge were mapped to the wrong Steam handlers). Scripts compiled with 0.2.0 that use an ordered comparison should be compiled again.
- `hunex chs compile`: new recipes for `_TQST`, `_STRR`, `_SELA_SAVE`, `_FADW`, `_TSQK`, `_FCLT`, `_TMSQK`, `_TNOP`, `_TRDAS`, `_TSELS` and `_TSHK`. These opcodes require a patched executable. No such executable or patch is included.
- `hunex-chs`: `is_stock_opcode` tells you whether an unmodified `WoH.exe` handles an opcode. The [opcode table](docs/formats/opcodes.md) has a matching "Stock game" column.
- Checked against the Mahoyo update of 2026-12-23 (Steam build 27223256), which adds Korean. All 250 scripts convert to text and back byte for byte, and the text, font and image commands read the new Korean files.
- Fix the font guide, which used the Japanese glyph table with the English atlases. It now uses `Font010000.ccit`, and explains the file names and how wide to make an added glyph.
- Images: raise the canvas limit so that Tsukihime's panoramas and bordered 11200x7500 images load, and report invalid dimensions.

## 0.2.0

- `hunex chs compile`: compile Switch script text to a Steam `.chs` file. It holds a parser for `_NAME(arguments);` statements, the engine recipe table for 97 commands, and a lowering with labels, conditionals, jumps and messages. It emits no Debug records and interns strings in first-use order.
- `hunex-chs` APIs: `source` parses Switch script text, `normalize` reduces a program to the Debug-free form used for comparison, `compile` lowers statements with the recipe table, and `compare` classifies a scene as exact, shape or authored.
- Verified in game: a Mahoyo scene compiled from Switch text plays through in the Steam release of Witch on the Holy Night.
- `hunex chs compile`: lower `_TOMP(n)` to 0x1C2, `_SBAS(child,parent)` to 0x25C, `_FCSP(duration)` to 0x25E, `_VPL2` to VPLY followed by 0x25F, `_VCWT()` to 0x260, and `_RTM2()` to 0x261. These opcodes require a patched executable.
- Switch writers: the MRG set writer (index, names and layout), the Switch MZX0 encoder, the `allscr.mrg` writer (`switch-script pack`), the script text writer (`switch-text import`), and the Nintendo OPUS writer (`nopus from-ogg`). Each one is checked on the sample files.
- Corpus counts, cumulative over 249 Mahoyo scenes: 162 match exactly, 216 including shape matches (source-numeric drift only), 242 including reviewed release edits (authored).

## 0.1.0

First release. It contains:

- hunex-chs: decoder for `.chs` compiled scripts (Hunex and Buriko headers), exact re-encoding, lifting to a symbolic form with labels and strings, lowering, and an editing API. The third operand of 0x7B is a string pointer, relocated by lifting and lowering.
- hunex-lenzu: LenZu decoder with checksum verification, a compressor (greedy LZ77 with a Huffman table, limited to the envelope measured on the original streams), and a literal-only mode.
- hunex-hfa: reader and writer for HFA script archives in the packed layout; the table can be read without the data. Repeated names are kept.
- hunex-cli hfa: `unpack` gives repeated or reserved names a numbered file name, and the manifest records each entry's file and archive name, so `pack` restores the original names. `data00000.hfa` unpacks and packs back byte for byte.
- hunex-ctd: reader and writer for script text (`.ctd`) bodies, with line lookup by id, and export and import one line per id.
- hunex-ogg: Ogg page reader and writer with CRC checks.
- hunex-hw: reader and writer for `.hw` audio (64-byte header and Ogg Vorbis payload).
- hunex-nopus: reader for Nintendo OPUS audio, and a remux to Ogg Opus (RFC 7845) that copies the packets unchanged.
- hunex-mzx: MZX0 decoder and encoder for the PC and Switch variants. The PC decoder resets its repeat value at each 4096-word window; the encoder writes literals and back-references only.
- hunex-mzp: MZP container reader and writer, with the PC and Switch size rules and 0xFF padding.
- hunex-image: background images. HEP palette tiles abut at full size into an RGBA canvas, and encode back to MZP. `from-png --like` keeps unchanged tiles byte for byte and re-encodes changed ones. Font atlases (bitmap type 0x01) use a swizzled palette order.
- hunex-cbg: CompressedBG images (`.cbg`). Decodes all 537 sample files to RGBA. The canonical encoder reproduces each sample byte for byte, and a simple encoding with literal runs and equal weights is also available. The `cbg info`, `cbg to-png` and `cbg from-png` commands (with `--like` and `--simple`) use it.
- hunex-ccit: glyph tables (`.ccit`) with both record forms, lookup by character, and insertion and replacement that keep the codes sorted and the indices dense.
- hunex-mrg: MRG archive sets (index, names, entries read by seek).
- hunex-nx: NXX wrappers (zlib and gzip), BNTX parsing, block-linear deswizzle, and BC7, BC4, BC3 and RGBA8 decoding. BC3 takes color from the color block and alpha from the alpha block, as the standard format does. Checked on two masks.
- hunex-switch-text: `script_text.mrg` offset tables and `$` line lookup.
- hunex-cli (`hunex`): commands for chs, hfa, lenzu, ctd, hw, nopus, mzp, image, font, mzx, mrg, nx, switch-text and switch-script. See the [README](README.md) and [docs/cli.md](docs/cli.md).
- Format notes in `docs/formats/`, and `THIRD_PARTY_LICENSES.md`, which is included in the release zips.
