# GOTO

GOTO jumps unconditionally to a label in the same script. It shows nothing, plays no sound and does not wait. Scripts use it to skip over an alternate block or to return to an earlier point.

On Steam the compiler emits opcode `0x18`, which jumps to the label's bytecode offset. On Switch, GOTO is skipped while a mode word is nonzero. The Steam jump has no such guard.

Source spelling: `_GOTO(LBL_018)`.

## Operands

| Position | Meaning | Values |
|---|---|---|
| 0 | Label: a symbolic name in the same script. | For example `LBL_018`. The corpus uses one label per call, across 34 distinct labels. Every label is defined in the same script [data]. |

## Using it

Example: `_GOTO(LBL_018);` continues at the statement that follows the label `LBL_018`.

- The corpus has no numeric or cross-scene GOTO targets [data]. A change of scene is done with JUMP.
- On Switch the jump is skipped while the mode word at `[0x351a28]` is nonzero [code] (T `0x779a8–0x779b4`). On Steam the jump is always taken [code] (S `0x14007cad0`).
- A malformed target or a branch cycle can stall the script, even though GOTO does not wait [inferred].

## Switch build

[code] `label` is an unconditional local branch. T `0x779a8` loads the mode word through `[0x351a28]`. If it is nonzero, the statement is skipped (`0x779b4`). Otherwise the argument is copied and the label resolver `0x592c0` is called at `0x7c304`. The returned pointer becomes the continuation and execution resumes at once (`0x7c30c–0x7c310`). It changes no flags and has no wait, drawing or audio effect.

[code] The general interpreter budget still yields after 1,000 statements (T `0x76738–0x7673c`). This is separate from any wait that GOTO itself causes, which is none.

### Mahoyo Switch

[code] Witch on the Holy Night dispatches GOTO by a compare at W `0x57794`, which branches to W `0x58384`. That handler checks the halfword behind the pointer at `[0x828]` and goes to the unknown-command path at W `0x57508` if it is nonzero. The rest of its handler is not checked on this page.

## Steam build

[code] The compiler resolves the label to a bytecode offset, pushes it and emits `0x18` (the hunex-chs compiler; recipe `_GOTO`). The handler at S `0x14007cad0` pops the target, assigns it to the VM instruction pointer at `+0x38`, and returns 0 (S `0x14007cae2–0x14007caff`). `0x18` is one of the base VM opcodes, which the VM constructor installs in its own handler table rather than with the named commands (S `0x14007a4ca`). It changes no flag bank and starts no task, sound or drawing.

[data] Mahoyo's 250 raw files contain 198 `0x18` calls, including macro and label lowering, so these are not 198 recovered GOTO statements. Example: `raw/1_0.chs@0x7c40` follows the return macro's target push.

## Differences

[code] Switch resolves the label at run time. Steam has the label as a bytecode offset fixed at compile time. Steam's `0x18` does not carry the Switch mode guard (T `0x779b4`; S `0x14007cad0`).

## Usage

[data] 101 lexical occurrences in the Tsukihime script corpus, of which 9 are early (`dump/scr*.txt:1`). Example: `dump/scr0021.txt:1`, statement 705, `_GOTO(LBL_018);`, between an IF__ branch and a ZY alternative label.

## Unverified

[inferred] The state carried across a GOTO branch, and the target statement it reaches in `dump/scr0021.txt`, are not checked.
