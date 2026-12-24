# STBR

STBR sets how a picture slot is blended onto the picture behind it: plain alpha-over, or one of about thirty blend modes such as multiply, screen, dodge or burn. Scripts use it for a glow, a light flare or a dark wash. It changes how later draws of the slot are composited. It does not move the slot and it does not wait. WoH.exe has a stock opcode, `0x252`, so an unmodified WoH.exe runs the call. The two builds' blend formulas differ for several modes (see Differences).

Source spelling: `_STBR(19,1,11)`.

## Operands

| Position | Meaning | Unit or values | Default |
|---|---|---|---|
| 0 | Slot | 0 to 39 on Switch; 0 to 63 on WoH.exe [code] | 0 |
| 1 | Blend mode | Switch selector 0 to 29; a value of 0 is stored as 255, the plain mode [code] | 0 |
| 2 | Switch: replacement mode. WoH.exe: not used, the value stays on the stack [code] | Switch: when present and 0 or more, it replaces operand 1, with the same 255 rule [code] | none |
| 3 | Switch: not read [code]. WoH.exe: the policy. 1 sets the node flag for every mode, -1 sets it for mode 5 only, any other value clears it [code] | WoH.exe: -1 when absent [code] | -1 on WoH.exe |

## Using it

Example: `_STBR(4,23);` sets slot 4 to the screen blend, selector 23. Later draws of slot 4 use that blend. The call is at `dump/scr0001.txt` statement 64.

Traps:

- [code] A blend mode stays on its slot until it is changed. `STCC` does not clear it, but a fresh `STCH` resets it (see Switch build).
- [code] On Switch the third operand replaces the second, not the other way round, and only when it is present and 0 or more.
- [code] Selector 0 is plain alpha-over. Selectors 3 and 27 have no shader (see Selectors).
- [code] The call does not wait.
- [inferred] A mode that WoH.exe draws differently from Switch (see Differences) looks different on WoH.exe even though the script is the same.

## Switch build

[code] Dispatch at T `0x7942c` calls the handler at T `0x62120` and then continues at T `0x76730`.

[code] Slot: if operand 0 is absent the slot is 0. If it is above 39 as an unsigned value, the handler stops and changes nothing (T `0x621c0` to `0x621c4`).

[code] Mode: if operand 1 is absent the mode is 0. The mode byte is the low byte of the value, except that a low byte of 0 is stored as 255. It is stored at the stage's per-slot byte at context `+0x7c` plus the slot (T `0x621c8` to `0x62208`).

[code] Replacement: operand 2 is read only when the argument count is 3 or more (T `0x6220c`). If it is present and 0 or more (T `0x62230`), its byte replaces the mode byte, with the same 255 rule (T `0x6223c` to `0x62244`). Operand 3 is never read (T `0x62120` to `0x6225c`).

[code] The handler prepares a stage snapshot the first time it runs while the flag at context `+0x7be` is clear, and sets the flag (T `0x62164` to `0x62198`). It returns zero and installs no wait (T `0x6224c`).

### Blend tables

[code] Each selector maps to a draw kind through a table at T `0x2ae1b8`, read by T `0x9f560`, and to a shader index through a 45-entry table at T `0x2ae104`, read by T `0x9f530`. Both index with the selector minus 1. Values outside 1 to 45 give zero.

[code] Selectors 0 and 2 use the plain path. Every mode that reads the destination uses draw kind 7. A kind-7 slot is first drawn into offscreen target 2 with mode `0x1b` (T `0x38280` to `0x382e4`), and the blend program then composites target 2 (T `0xb0d70`, source 2, T `0x3834c` to `0x38354`). The shader index selects a `shader/nexl_nxshader_*.bnsh` path from the 16-byte table at T `0x34c980`.

### Reset rules

[code] A fresh `STCH` writes the slot's blend byte. The byte is 255 when the stage value at `+0x7ac` is below 1, or when the image's registry record has bit 8 set at `+0x40`. Otherwise it keeps the stage value (T `0x61bc0` to `0x61bf4`). A reference create (`STCH` operand 18, or `SCH2` with a reference) copies the source slot's byte (T `0x60920`). `STCC` has no fixed-offset store to that byte (T `0x61fb0` to `0x620dc`), so the byte survives a clear.

[knife] The new blend reaches the screen at the next commit, not at the call.

### Mahoyo Switch

[code] The Witch build (Mahoyo's Switch version) dispatches `STBR` at W `0x59fc8`, which calls `0x42590` (W `0x59fd4`).

[knife] The Witch build uses its own shader choices for some selectors: 1 and 30 are additive; 2 is plain alpha; 4 darkens with colour alpha; 6 lightens with colour alpha; 7 multiplies into the destination; 9 screens with colour alpha; 26 and 29 copy without blending. Other selectors use the Tsukihime table.

## Selectors

| Selector | Switch shader | Calls in the corpus |
|---|---|---|
| 0 | plain alpha-over (`default`) | 65 explicit, plus implicit plain slots |
| 1 | ps_add | 221 |
| 2 | default | 12 |
| 4 | ps_darken | 24 |
| 5 | dodge | 281 |
| 6 | ps_lighten | 30 |
| 7 | ps_mul | 863 |
| 8 | noalpha | 7 |
| 9 | ps_screen | 95 |
| 10 | sub | 627 |
| 11 | ps_add (same as 1) | 3161 |
| 12 | ps_burn | 104 |
| 13 | ps_darken | 48 |
| 14 | differnce | 42 |
| 15 | differnce5 | 145 |
| 16 | ps_dodge | 233 |
| 17 | ps_dodge5 | 3474 |
| 18 | exclusion | 74 |
| 19 | hardlight | 482 |
| 20 | ps_lighten | 53 |
| 21 | ps_mul | 106 |
| 22 | overlay | 1369 |
| 23 | ps_screen | 1909 |
| 24 | softlight | 1388 |
| 25 | ps_sub | 115 |
| 26 | hardlight_ex | 1 |
| 28 | add | 9 |
| 29 | sub_noalpha | 1 |

Selectors 3 and 27 have no shader and no calls. Selector 30 is in the Switch table and draws additively [code] [knife], but no script uses it.

[knife] Mode 8 (noalpha) draws as plain alpha-over while the slot's alpha target is below 1, and as the noalpha shader otherwise.

## Blend formulas

Notation: `D` is the destination colour, `S` the sampled source colour, `S.a` its alpha, `O` the slot opacity, `K` the blend colour (white, so `K = 1`), and `w = S.a·O` unless a mode says otherwise. Where a mode gives `out = D + w(q − D)`, the result is `D` when `w = 0`. All these modes write alpha 1 except `default`.

- 0 plain: `RGB = S·K`, alpha `w`, blended `S·K·w + D·(1 − w)`.
- 1 and 11 ps_add: `q = min(D + S·K, 1)`, `out = D + w(q − D)`.
- 2 default: `RGB = S·K`, alpha `w`. The blend is `S·K·w + D(1 − w)`. The branch that uses the blend colour's white flag is never taken on Switch.
- 4 and 13 ps_darken: `q = min(D, S·K)`, `out = D + w(q − D)`.
- 5 dodge: `t = max(1 − S·K·w, 0)`, `thr = 1` if `D > 1/255` else `0`, `out = min(D/t, thr)`. A zero `t` gives `thr`. There is no zero-weight exit.
- 6 and 20 ps_lighten: `q = max(D, S·K)`, `out = D + w(q − D)`.
- 7 and 21 ps_mul: `q = D·S·K`, `out = D + w(q − D)`.
- 8 noalpha: the shader outputs `S·K` with alpha 1 and does not read the destination. The captured composite is an opacity lerp in the u domain (see Differences).
- 9 and 23 ps_screen: `out = D + w·S·K·(1 − D)`. This is for 9. For 23, the same form applies with `q = 1 − (1 − D)(1 − S)`.
- 10 sub: `out = max(D + w(S·K − 1), 0)`.
- 12 ps_burn: `q = 0` if `S·K ≤ 0`, else `max(0, 1 − (1 − D)/(S·K))`, `out = D + w(q − D)`.
- 14 differnce: `q = |D − S·K|`, `out = D + w(q − D)`.
- 15 differnce5: `out = |D − S·S.a·O·K|`, with alpha 1.
- 16 ps_dodge: `den = max(1 − S·K, 0)`, `q = 1` if `den ≤ 0`, else `min(D/den, 1)`, `out = D + w(q − D)`.
- 17 ps_dodge5: `t = max(1 − S·K·w, 0)`, `thr = 1` if `D > 3/255` else `0`, `out = min(D/t, thr)`. A zero `t` gives `thr`.
- 18 exclusion: `e = S·K + D − 2·S·K·D`, `out = D + w(e − D)`.
- 19 hardlight: `h = 2·D·S·K` if `S·K < 0.5`, else `1 − 2(1 − S·K)(1 − D)`, `out = D + w(h − D)`.
- 22 overlay: `o = 2·D·S·K` if `D < 0.5`, else `1 − 2(1 − D)(1 − S·K)`, `out = D + w(o − D)`.
- 24 softlight: `e = 2(1 − S·K)` if `S·K < 0.5`, else `1/(2·S·K)`, `q = D^e`, `out = D + w(q − D)`. The upper exponent is `1/(2·S·K)`, with the halving applied to the reciprocal.
- 25 ps_sub: `q = max(D + S·K − 1, 0)`, `out = D + w(q − D)`.
- 26 hardlight_ex: `su = min(S·K/S.a, 1)`, `h = 2·D·su` if `su < 0.5`, else `1 − 2(1 − su)(1 − D)`, `out = D + w(h − D)`.
- 28 add: `out = min(D + S·K·O, 1)`, with alpha 1. The weight is `O`, not `w`.
- 29 sub_noalpha: `out = max(D + O(S·K − 1), 0)`.

[inferred] The u domain used for these fits is `u = Dsrgb(x)^(1/2.2)`, with `Dsrgb(x) = x/12.92` for `x ≤ 0.04045` and `((x + 0.055)/1.055)^2.4` otherwise. The output is `Esrgb(r^2.2)`, with `Esrgb(y) = 12.92·y` for `y ≤ 0.0031308` and `1.055·y^(1/2.4) − 0.055` otherwise.

## Steam build

[code] Opcode `0x252`, handler at S `0x140102d10`. It takes the top stack value as the slot and the next as the mode. It then skips the value below the mode and reads the value below that as the policy (S `0x140102d46` to `0x140102d55`). It ignores a slot above 63 as an unsigned value (S `0x140102d59` to `0x140102d5c`). For a valid slot it sets two flags at `+0x0` and `+0x8` of the slot's node to 1 (S `0x140102dac` to `0x140102db3`).

[code] Mode: the handler passes the mode through a conversion function at S `0x1400a1830`. Values 0 to 25 are stored unchanged, and other values store 0, so selectors 26 to 29 draw as plain alpha-over in an unmodified game. The result is stored at the node's `+0xcc` (S `0x140102dbb` to `0x140102dc0`).

[code] Policy: policy 1 sets the node's `+0xd0` to 1. Policy -1 sets it to 1 only when the mode is 5, before conversion. Any other policy sets it to 0 (S `0x140102dc7` to `0x140102dde`). The handler returns zero and installs no wait (S `0x140102de5` to `0x140102df1`). The sync forwards `+0xcc` and `+0xd0` to the node's virtual methods (S `0x14014a438` to `0x14014a4a0`).

[code] The compiler recipe `_STBR:0` (H `_STBR:0`) accepts one to four fields. The compiler pushes the fields in reverse, so the slot is on top, then the mode, then the third operand, then the fourth. The handler skips the third and reads the fourth as the policy. A missing fourth field is pushed as 0, then 1, then a subtraction (opcode `0x21`), which gives -1.

[data] Mahoyo: 9,652 calls to opcode `0x252` across the Mahoyo script dumps. These are static counts, not reachability.

[code] The stock resource table at `0x14020e000` maps selectors 1 to 25 to shader resources 110 to 133. Selector 26 uses 108 and 109. Selectors 16 and 17 use 124 and 125. Selector 18 uses 126. Stock draws use `SRCALPHA` and `INVSRCALPHA` with add (`0x14009e0ba` to `0x14009e134`). Selectors 5, 7, 9, 10, 15 and 17 switch to `ONE`/`ONE` when the draw flag at `0x14009df79` to `0x14009dfaf` is set.

[code] The shader constant `c3.x` is 1.0 for every draw unless the policy is nonzero and the selector is one of the `ONE`/`ONE` set (5, 7, 9, 10, 15, 17). The upload is at `0x14009e1e3` to `0x14009e212`, in the blend core at `0x14009de20`. With the policy at 0, `c3.x` is 1.0 for every selector.

[data] The Steam build's selector 11 (ps_add) matches the Switch's selector 1 in a fixed-slot comparison (RMSE 3.41). Selector 1 on the Steam stock table is too bright (RMSE 22.16). Stock resource 110 computes `min(D + S·O, 1)`, which is the Switch selector 28 formula, not selector 1.

## Differences

[code] The third operand has a different role on each build. On Switch it is the replacement mode. On WoH.exe it is not used, and the fourth operand is the policy.

[code] Stock WoH.exe formulas differ from Switch for these modes. Each entry gives the stock weight or term.

- 2 default: the stock source term is `S·O`. Switch uses `S·K·S.a·O`. They agree only when `S.a = 1`.
- 4 darken and 6 lighten: the stock weight is `O`. Switch uses `S.a·O`.
- 5 dodge: the stock threshold is `3/255` (Switch uses `1/255`), the weight is `O·max(S.a, c3.x)`, and the `max(t, 0)` clamp is missing. The `max(S.a, c3.x)` term is `O` when `c3.x = 1`.
- 7 mul and 9 screen: with `c3.x = 1`, the stock weight is `O`. Switch uses `S.a·O`.
- 8 noalpha: the Switch shader replaces the destination, and the draw applies `O` after it. The captured composite is an opacity lerp `D + O(S − D)`.
- 10 sub: the stock delta is not weighted by `S.a`.
- 12 burn: the stock formula has `1/255` offsets and a `1.0039216` gain. Switch has neither.
- 24 softlight: the stock shader writes the softlight value with alpha 1, so it ignores opacity. Its upper exponent carries a `1.01275` gain and a `0.0001` offset.
- 1 ps_add: the stock shader is too bright (see Steam build). Selector 11 matches Switch's selector 1.
- 26, 28 and 29: the handler turns them into 0, the plain draw (see Steam build).

[inferred] The compositing domain differs. Switch's fits are best in the u domain (RMS 0.63 against 1.47 in the byte domain at opacity 128 for a normal draw). Stock WoH.exe blends in the byte domain, so partially transparent draws and blend modes read darker or lighter in dark tones.

## Usage

[data] 14,940 calls in all, 1,518 of them in the early subset. The most common pattern is `STCH`, then `STBR`, then `STZ4` (6,097 calls). Example: `dump/scr0001.txt` statement 64, `_STBR(4,23);`, between `STCH` and `STZ4`. Mode 17 with an empty third field and fourth field 1 occurs 537 times.

[data] 37 calls carry an explicit third operand. The most common pairs are (1,11), nine times, and (1,28), eight times. One malformed spelling, `_STBR(1719)` in `dump/scr0421.txt`, has no selector and passes through unchanged.

## Unverified

[inferred] Only the selectors named above have been checked in game or against a fixed-slot comparison. The other modes are confirmed at formula level only.

[inferred] Selectors 25 and 28 have not been compared at opacity 255, and partially transparent sources have not been compared with the Switch composite for these modes.

[inferred] The target-2 draw colour and opacity, and whether target 2 is cleared before use, have not been traced on Switch.

[inferred] The exact NVN blend factors that apply `O` after the selector 8 shader have not been traced.

[inferred] Selector 1 has been compared only in a fixed-slot static comparison, not in play.

[inferred] A slot number the node table does not hold takes a path that writes through a null node pointer (S `0x140102d9e` to `0x140102dac`). Whether the table always holds 64 slots was not traced.
