# PGST

Records the current message page's identifier, which page search and backlog use. It shows nothing and waits for nothing. Stock Steam opcode `0x12a` exists, and it takes one integer.

Source spelling: `_PGST(-1)`.

## Operands

| Position | Meaning | Values and notes | Default |
|---|---|---|---|
| 0 | Page identifier | One integer. The corpus values run from -1 to 12011, and all fit in 16 bits. [data] | required |

Page identifiers are sequential in the corpus. For example, scr0017 runs `_PGST(243)` through `_PGST(276)`. [data]

## Using it

- The statement returns at once and installs no wait. [code]
- On Switch it stores the identifier and does nothing else. Search mode compares it with the target. [code]
- The corpus uses this command 17,202 times, 3,862 of them in scr0001 to scr0123. The usual neighbours are `_WNTY` before and `_CLO3` after (8,071 uses). Example: `_PGST(-1);` (scene 1, statement 3). [data]
- A save made inside a page resumes at that page's first message. [knife]
- An unusual record type restarts the scene from the page id. [knife]
- Mahoyo's Steam scripts use the matching opcode 7,614 times. [data]

## Switch build

[code] The handler at T `0x76f74-0x76f9c` evaluates operand 0 as a page identifier. In ordinary execution it stores a halfword at message state `+0x8c4` (`0x78098-0x780a4`) and continues.

[code] In the alternate scan or search mode (`0x3519d8` points to `0x1354e50`), it compares the sign-extended 16-bit identifier with the target through `0x351a70`. A match clears that mode at `0x7c604-0x7c610`.

[code] No fade, audio or completion wait is part of this path. [knife] Knife also reads the page id as variable F1122.

## Steam build

[code] Opcode `0x12a`, handler S `0x140109970`, registered at S `0x1400e7683-0x1400e7692`. The handler pops the value. When the state extent is above `0x462`, it stores a full dword at state `+0x1188`. It then calls S `0x1400e9510`, copies two global values into shared state at `+0x320` and `+0x324`, and returns 0 (`0x140109983-0x1401099cf`).

[inferred] This is page bookkeeping, with extra Steam state synchronisation. The full meaning of the helper and the copied globals is not traced (S `0x1401099a5`).

## Differences

[code] Switch stores only 16 bits and sign-extends them for page search. Steam stores a dword (T `0x780a0` and `0x76f94`; S `0x14010999c`). A value outside the 16-bit range therefore does not survive on Switch.

[inferred] Large identifiers could diverge between the two builds. Steam's helper and global updates also mean this command cannot be treated as a harmless no-op on every build.

## Unverified

- Search entry, read and backlog boundaries, and save and load ownership of the page state are not resolved. [inferred]
- Steam's page state across save, load and backlog is not traced (S state `+0x1188`; helper S `0x1400e9510`). [inferred]
