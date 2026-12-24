# WNTY

Marks the message that follows as a page break or a line break. `WNTY(1)` is a page break and `WNTY(0)` is a line break [knife]. On Switch the command shows no text and waits for nothing. Scripts use it before a message to say how the text should be laid out. Its visible effect on the message window is not yet confirmed on either build. On Steam, one form of the statement emits opcode `0x158`, which closes the message window like `_CLO2` and normally waits (see Steam build).

The plain `0` and `1` forms have no stock Steam opcode of their own. On Steam they compile to nothing, except in the case below: the value is kept as compiler state and applied to the next message call.

Source spelling: `_WNTY(1)`.

## Operands

| Position | Meaning | Values and notes | Default |
|---|---|---|---|
| 0 | Break mark | `1` marks a page break and `0` a line break [knife]. The Switch dispatcher reduces the operand to 0 or 1 before use [code] (T `0x78088-0x7808c`). Every corpus call uses 0 or 1 [data]. The Steam compiler accepts only the literal 0 or 1 [code]. | not stated |

## Using it

- On Switch, the statement returns at once and installs no wait. [code]
- On Switch, `_WNTY` does not display a message and does not start audio. [code]
- On Steam, a `_WNTY(0)` or `_WNTY(1)` statement emits no instruction. Its value is carried into the next message. The exception is when the compiler's F822 state is 1, which emits opcode `0x158` (see Steam build). [code]
- A following flag assignment of 63 sets the message mode to 0. Text containing `@n` sets it to 1. Both are applied at compile time to the next message. [code]
- In the corpus, `_WNTY(0)` appears 42,808 times and `_WNTY(1)` 15,759 times. [data]
- Example: `_WNTY(1);` (`scr0001`, statement 89), between `_WKST` and `_ZM01801`. [data]
- Mahoyo's Steam scripts use opcode `0x158` 16 times. These are not a count of authored `_WNTY` statements. [data]

## Switch build

[code] The dispatch at T `0x78084-0x78094` evaluates operand 0 through `0x55520`. It reduces the value to 0 or 1 and calls the setter `0x39dd0` with that value.

[code] The setter writes the value to the script variable F799 (`+0x63e`, message state). [knife] F799 is the page-break flag. The window style is a different variable, F1105, and is not set by this command. The command itself does not wait, show a message or start audio.

[code] The setter also writes window and message mode at `0x9e52a0` (T `0x39dd0-0x39dec`).

[inferred] This is presentation state, not a timer. The visible difference between a page break and a line break is not established from the setter alone.

## Steam build

[code] There is no one-to-one `_WNTY` opcode. The compiler records a `Wnty` state. Ordinary 0 and 1 forms emit no instruction and carry a flag that marks them as unproven (H `_WNTY:0`).

[code] When the compiler's F822 state is 1, the `_WNTY(0)` form pushes a constant 1 before its emitter call, then clears the F822 state (hunex-chs recipe `_WNTY:1`). The compiler's opcode table lists `0x158` with no operands (hunex-chs opcode table, entry `0x158`). [inferred] The emitted statement is opcode `0x158`, so the pushed constant is the value that such a statement would carry.

[code] Opcode `0x158` is registered at S `0x1400e77d5`, with its handler at S `0x14010b280`. That is the same handler that `_CLO2` (opcode `0x151`) uses. The handler pops no operand and does not branch on the opcode, so the pushed constant is never read. The statement does what `_CLO2` does: it resets the message window through a task and the script normally waits (see CLO2).

[code] The compiler applies the mode at lowering time. The message mode is the `Wnty` value plus 1. A following flag assignment of 63, before the next `_WNTY` or message, sets it to 0. Text containing `@n` sets it to 1. The emitted message call is opcode `0x140`. This is compile-time propagation, not a runtime mode setter.

## Differences

[code] Switch reduces any nonzero low-16-bit value to 1. The Steam compiler accepts only the literal forms 0 and 1 (T `0x78088`; H `_WNTY:0`, `_WNTY:1`, `_WNTY:2`, `_WNTY:3`).

[inferred] Compile-time state can differ from runtime state across jumps. A branch into the middle of a page may therefore carry a different break mark from the one on Switch.

[code] On Steam, the F822 path waits and closes the message window through the CLO2 task (S `0x14010b280`, `0x14010b386` to `0x14010b397`). Switch's `_WNTY` continues at once and does neither (T `0x78094`).

[data] The message backdrop style on Switch is set by F1105, not by this command (see the WKST page). A Steam backdrop selector trace (scr0003) showed no dependence on the `_WNTY` mode. [data]

## Unverified

- [inferred] Whether a page break (`WNTY(1)`) and a line break (`WNTY(0)`) look different on screen, on either build. Neither has been measured. Knife's reading of these two values as break marks is [knife] and describes the Japanese Switch build.
- [inferred] Branch-entry parity: whether a message entered by a branch gets the same break mark on Steam as on Switch.
- [inferred] Which corpus `_WNTY` calls take the F822 path on Steam, and whether a branch into a page reaches it, is not checked.
- [inferred] The compiler emits a value for opcode `0x158` although its opcode table lists no operands, and the stock handler reads none. Whether the value was meant as a mode is not settled, and the closing effect on Steam does not depend on it.
