# Image registry

The image registry is the engine's table of named images. A script names an image, for example in `_STCH`, and the engine finds that image's record by name. The record gives the logical size, the origin, the raster size (Steam only), the flags and a category, and the layer code uses these to place and anchor the picture. A modder uses the page to change an image's size or anchor, or to find out why an image does not show.

## What you can do with this

- Read an image's logical size and origin from its record, and compare the Switch and Steam records for the same name.
- Change an image's size or anchor by editing its record. Keep the record layout and the table's fixed size in mind.
- Find why an image does not draw. A name that is missing from the registry gives a null lookup. Check the name first, then the record.
- Add a new image name. The Steam table has no spare slots, so new records need a larger table (see Capacity).

## Switch build

The Switch table is an array of 72-byte records, one per image. Its position differs by game.

- Witch (W): records run from W `0x2f0070` to W `0x3ae3d8`, which is 10,821 records. [data]
- Tsukihime (T): records run from T `0x35f0c0` to T `0x462380`, which is 14,744 records. [data]

After the last record come three records with no name and the flag word `0xffff`. [data]

Within each record (offsets in bytes):

| Offset | Size | Field | Note |
|---|---|---|---|
| 0 | pointer | Body file name | Filled in when the file loads. [inferred] |
| 8 | pointer | Expression file name | Filled in when the file loads. [inferred] |
| 16, 20 | i32 each | Auxiliary values | Meaning unknown. |
| 24, 28, 32 | 4 each | Auxiliary words | Meaning unknown. |
| 36 | f32 | Logical width | [data] |
| 40 | f32 | Logical height | [data] |
| 44 | f32 | Origin x | [data] |
| 48 | f32 | Origin y | [data] |
| 52 | 4 | Auxiliary word | Meaning unknown. |
| 56 | u32 | Flag word | Low 16 bits hold the flags. Each game uses three low-16-bit values: 0x000b, 0x010b and 0x030b. [data] |
| 60 | u16 | Category | The most common values are 0 to 11 in both games. [data] |
| 62 | u16 | Size level | 0 to 3 in Tsukihime, 0 for every Witch record. [data] |
| 64 to 71 | | Unknown | Not used by the knife reader. [knife] |

Knife reads some bits of this record. Its offsets are 8 higher than the ones in this table, and the Tsukihime widths confirm that shift. In the flag word, byte 57 bit 0 means `STCH` leaves the layer without the default blend, and byte 57 bit 1 means the screen shake does not move the image. Byte 59 bit 0 marks a name that ends in an expression suffix (`_aa_bb`), and byte 59 bit 1 marks an image with one strip per language (overseas build). [knife]

The size level scales an image's pivots and its child images. Level 1 is half size, level 2 is a quarter and level 3 is an eighth. Level 0 is full size. [knife] In Witch's records this field is always 0. [data]

### How layers use the size and origin

- In Witch, the image's centre sits on the layer's position, and zoom and rotation turn about the pivot. [knife]
- In Tsukihime, the layer's position is offset by the image's shift. [knife]
- Witch takes the sprite's size from the texture itself, and the registry can disagree with it. Tsukihime takes the size from the registry. [knife]
- Witch's `_STCH` keeps the exact centre. Tsukihime truncates the centre toward zero. [knife]

### Expression names

Knife's lookup strips up to two trailing `_xx` parts from an unknown name and tries again. So an expression name (`NAME_AA_BB`) shares its body's metrics when it has no record of its own. [knife]

### Origin and centre

In every Witch record the origin is exactly half the logical size (within 0.0002). In Tsukihime, 9,677 of the 14,744 records differ from half size. [data] For an off-centre origin, the anchor of a Switch record does not match the Steam anchor, so a conversion that copies the origin needs care. [inferred]

## Steam build

The Steam table is an array of 72-byte records. The executable builds a lookup map from it. [code]

- The table starts at S `0x1402f5308`. [code]
- The named records run to S `0x1403b3670`, which is 10,821 records. [code]
- There are 35 more unnamed slots after them. The loop that builds the map ends when the next record address minus 8 equals S `0x1403b4040`. [code]

Within each record (offsets in bytes, little-endian):

| Offset | Size | Field |
|---|---|---|
| 0 | pointer | Body file name, NUL-terminated ASCII |
| 8 | pointer | Expression file name, or 0 |
| 16, 20 | i32 each | Auxiliary values, copied by the loader; meaning unknown |
| 24, 28, 32 | 4 each | Not read by the loader; meaning unknown |
| 36 | u16 | Logical width |
| 38 | u16 | Logical height |
| 40 | i16 | Raster width |
| 42 | i16 | Raster height |
| 44 | i32 | Origin x |
| 48 | i32 | Origin y |
| 52 | i16 | Flag word, low part |
| 54 | i16 | Flag word, high part |
| 56 | i16 | Category |
| 58 to 71 | | Not read by the loader |

The loader copies the flags and the category into a runtime descriptor at offsets 0x60, 0x64 and 0x68, and the geometry at 0x48 to 0x5c. [code]

The lookup map is keyed by the expression name when a record has one, and by the body name when it does not. A body with an expression is not a separate key. [code]

### Lookup and failure

The lookup at S `0x1400a0dc0` returns nothing for an empty name, and for a name that is not in the map. It creates no default record. [code]

The `_STCH` handler at S `0x140101610` calls the lookup at S `0x140100ac4`. When the lookup returns nothing, the handler prints a diagnostic about a missing image record (S `0x140100ad1` to `0x140100b01`) and carries on. It does not stop. The registered size calculation is skipped for that image, so the record's size is not used. [code]

Two other callers read the record without a check. One reads a flag at S `0x1400a1671` straight after the lookup at S `0x1400a166c`. The other reads the size at S `0x1401059a5` and `0x1401059ac`. A missing name in either path is not handled. [code]

### Anchor

For `CC` anchoring, the sprite is placed at the negative half of the logical width and height (S `0x140100d12` to `0x140100d72`). The origin field and the image's own canvas are not used. [code]

The inherit path, used by `_SCH2` and by `_STCH` with a reference slot, subtracts one origin from the other (S `0x140100b89` to `0x140100bba`). It does not compute a new anchor. [code]

### Capacity

The Steam table has 10,856 slots: 10,821 named records and 35 unnamed slots, with no spare room for more named records. Adding records needs a larger table, with the start and end operands of the loop changed to match and relocation entries for the two pointer fields. [inferred] The loader copies its descriptors, and no write to the table was found in the consumers that were checked. [inferred]

## Differences

- Witch sizes come from the texture itself, and Tsukihime sizes come from the registry. A Switch record and its Steam record can therefore give different sizes. [knife]
- A Switch record has no raster size. The Steam record has one. [data]
- Mahoyo's Steam records follow from its Switch records by rule. Logical width and height are the Switch floats truncated. The origin is the truncated Switch origin. The raster size is the logical size times 3 for width, and the logical height times 540 / 181 for height, rounded. A low flag word of 0x010b becomes 0x000b in Steam, and every other flag keeps its value. Of Mahoyo's 10,821 records, 10,798 follow the geometry rule exactly, and all follow the flag rule and keep their category. [data]
- A shared name does not mean the same geometry. Compare the two records before reusing one. [inferred]

## Open questions

- Do the Witch record's bytes 64 to 71 matter to the engine, and do the Witch flags for overseas strips and variants use the same bits as Tsukihime?
- Which registry names does the title, menu, config and gallery use? A complete list is not known.
- What does each unknown auxiliary field (16 to 35, 52 and 58 to 71) control?
