# 05 PDB reader

## Goal

Read the debug symbols that ship with the game's C++: every function name (also the ones the
export table leaves out), class and struct layouts with member offsets (base classes and
engine types included), member type names and enum values. A small command line:

```text
syms "UMistSomeClass::*"     -> address, size, name of each matching symbol
members UMistSomeClass        -> offset, member, owning class (base classes included)
enum EMistSomeEnum            -> value, name
dis "UMistSomeClass::Func"    -> disassembly (see 07)
--live                        -> use the game exe instead of the Modkit DLL
```

## Needs

Windows `dbghelp.dll` (via `ctypes`, comes with Windows), `pefile` (image base, size, sections).
Binaries with their PDB next to them:

- `<Modkit>\Game\Binaries\Win64\UnrealEditor-Mist.dll` + `.pdb` (the game module, editor build)
- `<Game>\Binaries\Win64\BellwrightGame-Win64-Shipping.exe` + `.pdb` (the live game)
- `<Modkit>\Engine\Binaries\Win64\UnrealEditor-*.dll` + `.pdb` (engine modules: UMG,
  EnhancedInput, Engine, ...)

## Method

1. `pefile.PE(image, fast_load=True)`: take `OPTIONAL_HEADER.ImageBase` and `SizeOfImage`.
2. `SymSetOptions(SYMOPT_UNDNAME | SYMOPT_DEFERRED_LOADS | SYMOPT_FAIL_CRITICAL_ERRORS)`,
   `SymInitializeW(handle, <folder of the image>, False)`; any unique value works as the
   "process" handle, so several modules can be open at once with different handles.
3. `SymLoadModuleExW(handle, None, image, None, ImageBase, SizeOfImage, None, 0)`.
   **Pass the image size**: without it `SymFromAddr` fails later with error 126.
4. **Symbols:** `SymEnumSymbolsW(handle, base, mask, callback, None)` with masks like
   `UMistSomeClass::*`; the callback gets a `SYMBOL_INFOW` (set `SizeOfStruct = 88` and
   `MaxNameLen`). **Name an address:** `SymFromAddrW` (returns the displacement: print
   `Name+0xNN`).
5. **Types:** `SymGetTypeFromNameW` gives a type index; `SymGetTypeInfo` with
   `TI_GET_CHILDRENCOUNT` (13) and `TI_FINDCHILDREN` (7; a buffer of count, start, then the
   child ids) lists members; per child `TI_GET_SYMTAG` (7 = data member, 18 = base class),
   `TI_GET_OFFSET` (10), `TI_GET_SYMNAME` (1; free the returned string with `LocalFree`),
   `TI_GET_TYPEID` (4, for member type names and to recurse into base classes, adding the
   base class offset).
6. **Enums:** children of the enum type; `TI_GET_VALUE` (11) returns a VARIANT: read the
   variant type (u16 at 0) and the value at offset 8 (I1, UI1, I2, UI2, else I4).
7. Read code bytes for disassembly with `pe.get_data(address - ImageBase, size)`.

## Pitfalls

- The live exe's PDB gives **no function sizes**: read a fixed window (for example 0x400
  bytes) and stop at the function's end by eye or at the next symbol. It also inlines more.
- `pefile.PE(..., fast_load=True)` does not parse exports; when you need the export table
  (100k+ names in the Mist DLL), raise `max_symbol_exports` (for example `10**7`): the default
  cap of 8192 silently truncates it.
- The Modkit DLL and the live exe are **different builds** (the exe is usually newer). Say in
  every note which one a value came from, and prefer the exe for "what the game does now".
- Loading takes a few seconds; keep one instance open for many queries.
- Don't name the script `pdb.py` or `dis.py` if anything else in the same folder imports the
  standard modules of those names.

## Done when

- `members` on a known class lists its members with offsets, including members inherited from
  engine base classes (for example `AActor` members at the start).
- `enum` on a known game enum gives values that match the in-game order.
- `SymFromAddr` names the target of a `call` in a disassembled function.
