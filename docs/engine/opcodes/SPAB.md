# SPAB

SPAB has no effect on Steam, where its opcode (`0x223`) runs an empty handler. On the Switch builds the main dispatcher skips it, so it has no visible or audible result. It takes no operands and does not wait.

Source spelling: `_SPAB();`.

## Switch build

[data] The main dispatcher of Tsukihime's Switch build has no site for the code, and neither does the main dispatcher of Mahoyo's Switch build, so the statement is skipped there. Mahoyo's build has a compare for the code in a later dispatch pass (W `0x5618c`), whose block is shared with other codes. The handler that block reaches is unknown [inferred].

[knife] Knife treats SPAB as a no-op: it falls to the dispatcher's default case on Witch on the Holy Night.

## Steam build

[code] Opcode `0x223` (recipe `_SPAB:source`, no operands, call 547). The handler at S `0x140009c00` is two instructions: it clears the return value and returns. It reads no operands, sets no state, and creates no wait.

## Differences

[code] The Steam handler is a stub. On Switch the main dispatchers skip the code, so the command does nothing unless the later Mahoyo compare reaches a handler, whose identity is unknown [inferred].

## Usage

[data] 1 call in the Mahoyo corpus, `_SPAB();`. This is a static count, not an execution count.

## Unverified

[inferred] The purpose of SPAB is unknown. The Mahoyo compare at W `0x5618c` may reach a real handler, so the Switch no-effect result is not fully settled.
