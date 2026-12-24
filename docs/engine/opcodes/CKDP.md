# CKDP

CKDP builds an analogue clock out of five layers: a face, an hour hand and a minute hand, each with a shadow. Scripts use it to show a time in a scene. The statement does not wait.

Source spelling: `_CKDP(9,9,48,-234,-448,1000,35);`.

## Operands

| Position | Meaning | Unit or values | Default |
|---|---|---|---|
| 0 | Layer | first of five layers; 0 to 34 on Switch [code]; 0 to 58 on Steam [code] | 0 |
| 1 | Hour | hour shown on the hour hand [inferred] | 0 |
| 2 | Minute | minute shown on the minute hand [inferred] | 0 |
| 3 | X | script units from the clock centre, 1280 by 720 [knife] | 0 |
| 4 | Y | script units from the clock centre, 1280 by 720 [knife] | 0 |
| 5 | Zoom | 1000 is 100 percent [knife] | 1000 |
| 6 | Grade mode | colour-grade mode of the face and hands; 1 makes them black [knife] | 0 |

## Using it

Example: `_CKDP(9,9,48,-234,-448,1000,35);` builds a clock on layers 9 to 13 at the given position, showing 9 and 48.

Traps:

- [code] On Switch, a layer above 34 exits without drawing anything. On Steam, the limit is 58.
- [knife] The clock covers five layers: the layer you give and the four after it.
- [knife] Each hand has a shadow drawn at 64 alpha, offset by the zoom.

## Switch build

[code] The Mahoyo Switch build dispatches CKDP at W `0x576bc` (the code is `KDP`, constant `0x4b4450`) and branches to `0x58954`, which calls the handler at W `0x73a0`. The handler reads operand 0, defaults it to 0, and exits to `0x7b80` when it is above 34. Operands 1 to 6 are each read with a default of 0.

[data] Tsukihime's Switch build has no dispatch for the code and no uses.

## Steam build

[code] Opcode `0x380` (recipe `_CKDP:source`, seven integer operands, call 896). The handler is at S `0x1401055e0`.

[code] The handler pops seven values. The first is the layer. It is compared with 58 (`0x3a`), and any layer above 58 leaves the handler at once, returning 0. The handler then reads the other six values, in the order of the table above [inferred].

[code] The handler allocates objects and calls engine functions for each layer it sets up [inferred as the clock's drawing]. Which of the five layers are drawn, and the clock's shape, are not settled by the reading.

## Differences

[code] The Switch build stops at layer 34. The Steam handler stops at layer 58. Both return without a wait.

## Usage

[knife] Knife's command table records 21 uses in the Witch corpus. This is a static count, not an execution count.

## Unverified

[inferred] Which layers the Steam handler draws, and whether it draws the same five-layer clock as the Switch build.
