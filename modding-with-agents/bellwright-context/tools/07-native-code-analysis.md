# 07 Native code analysis

## Goal

Read how a mechanic really works when it is C++ and not Blueprint, when a mod depends on it:
formulas, constants, timers, radii, which class runs which override, where a value a mod
cannot read is kept. The PDB (`05`) says which function to read; this tool reads it.

Output should always be a **finding with its source and status**: which binary, which
function, "read from code, not tested in game" until the person tested it.

## Needs

The PDB reader (`05`), `capstone` (x64 disassembly), `numpy` (fast scans over the code section),
`pefile` (sections, file offset to address).

## Method

**Disassemble one function.** `capstone.Cs(CS_ARCH_X86, CS_MODE_64)` with `detail = True` over
the function's bytes. Name every `call`/`jmp` target and every `[rip + disp]` operand with
`SymFromAddr` (target = instruction address + size + displacement). That alone makes most
functions readable.

**Techniques that worked:**

| Question | Technique |
|---|---|
| Who calls function F? | Scan the `.text` section for `E8 rel32` calls with numpy: for each `E8` byte, target = position + 5 + int32; keep those equal to F's address. Name each caller with SymFromAddr |
| Where is this UI text used? | Find the text's UTF-16 bytes in the binary, convert its file offset to an address (pefile sections), then scan for `lea reg, [rip + disp]` instructions that point at it |
| Which override does a class run? | Find the base function in the base class's vtable, read the same slot in the subclass's vtable, name the entry |
| A lambda or a callback? | Lambdas have no export; follow `lea rdx, [rip - X]` thunks into the code they point at |
| A constant (radius, factor) | Floats/doubles loaded with `movss`/`movsd` from `[rip + disp]`: read the 4/8 bytes at that address |
| A console variable's effect | Find the cvar's name string, its registration, then the code that reads the variable (often its only user) |

**Live game.** The shipping exe loads at its image base (for example `0x140000000`). Its PDB
has no function sizes: disassemble a fixed window. Cross-check important findings in both
binaries; the exe is the build players run.

**Blueprint side.** A Blueprint event graph only runs script if its package imports Function
objects; a Blueprint whose package imports none has no logic of its own (quick filter before
reading graphs).

## Pitfalls

- **The person's in-game test beats the code reading.** When a test contradicts a finding,
  look for what the reading missed (often a split between classes: one subclass runs its own
  override).
- Inlined code is invisible to symbol searches: if a function seems to have no callers,
  search for its body's pattern or for reads of the member it touches.
- Hard-coded constants cannot be changed by a mod; say so in the finding.
- Unused classes and functions exist in the binary too: being in the code proves nothing
  about the game.
- Keep findings short and testable: the formula, the constants, and one in-game test that
  would confirm it (for example "about 30 harvests at two skill levels").

## Done when

- A disassembled function shows named call targets and named globals.
- The caller scan finds the callers of a known function, matching what the code reads like.
- One finding was confirmed by an in-game test the person ran.
