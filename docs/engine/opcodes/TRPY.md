# TRPY

Does nothing on the Switch build. On Steam it runs a service handler that takes one integer index. The handler's indexed paths (indices 1 to 26) appear to update achievement or progression state, not text timing or pictures. [inferred] Stock Steam opcode `0x138` exists.

Source spelling: `_TRPY(28)`.

## Operands

| Position | Meaning | Values and notes | Default |
|---|---|---|---|
| 0 | Index | Signed integer. 1 to 26 select the indexed Steam paths. Other values skip them. [code] | not read on Switch |

## Using it

- The statement returns at once and installs no wait. [code]
- On Switch, the operand is not evaluated, and the command changes nothing. [code]
- On Steam, index 28 misses the indexed paths, but the common configuration scan still runs. [code]
- Only one Tsukihime script uses it: `_TRPY(28);` (`scr0529`, statement 211), between `_FADS` and `_IF__`. [data]
- Mahoyo's Steam scripts use the matching opcode 35 times. [data]

## Switch build

[code] TRPY has no Switch handler. The first-letter dispatch table at T `0x2355d0` and the T-family comparisons lead to `0x76730`.

[code] The command has no state writes, no visible or audible effect and no completion wait.

### Mahoyo Switch

[knife] Knife reads Mahoyo's Switch dispatch as dropping TRPY, so it costs nothing there.

## Steam build

[code] Recipe: one integer operand (H `_TRPY:0`), emitting opcode `0x138`. Registration at S `0x1400e76f1-0x1400e7700` selects handler S `0x140109a50`.

[code] The handler pops a signed index. For indices 1 to 26 it jumps through a table at `0x140109c54`. It checks persistent bitsets and calls `0x14004c0b0`, `0x14004b850` or `0x14004ba00` on the selected paths. It then returns 0 (`0x140109a72-0x140109c51`).

[code] For values outside 1 to 26, the indexed branch is skipped, but the common configuration scan still runs at `0x140109be3` (S `0x140109a7d`).

[inferred] The indexed paths appear to update achievement or progression state. The names and external effects of the service calls are not traced (S `0x140109ad0-0x140109b83`).

## Differences

[code] Switch ignores the command. Steam runs a service handler, and always runs the configuration scan.

[inferred] Operand 28 is outside Steam's indexed range, so the indexed paths are skipped. The common scan still runs, so Steam is not a complete no-op for this value.

## Unverified

- The external side effects of the shared configuration scan were not observed. The Switch reading above stands. [inferred]
- Trace `_TRPY(28)` at scr0529 statement 211 on Switch and compare it with a standalone Steam run of operand 28. Watch the configuration and service calls, and check that the following statement runs the same way. This would settle the externally visible side effects of the shared scan (T `0x76730`; S `0x140109a50`).
