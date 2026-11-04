# 06 Reflection reader

## Goal

Answer "can a Blueprint see, call or bind this?" for any game class or struct without opening
the editor: each UPROPERTY with its flags (BlueprintVisible, BlueprintReadOnly,
BlueprintAssignable, Edit, SaveGame, access) and metadata (for example `BindWidget`), and each
UFUNCTION with its flags (BlueprintCallable, BlueprintPure, BlueprintEvent, Static, access).
This is the first check for every mod idea: most "can a mod do X?" questions end here.

```text
class UMistSomeScreen [UMistOther ...]   -> properties and functions of each class
struct FMistSomeStruct                   -> properties and struct metadata
--live                                   -> the game exe instead of the Modkit DLL
```

## Needs

The PDB reader (`05`) and `pefile`; the raw bytes of the binary.

## Method

Unreal's header tool (UHT) generates static descriptor objects for every reflected class; the
PDB names them, so their bytes can be read directly from the binary:

- **Properties:** symbols `Z_Construct_UClass_<Class>_Statics::NewProp_<Prop>` (structs:
  `Z_Construct_UScriptStruct_<Struct>_Statics::NewProp_<Prop>`). Layout (FPropertyParamsBase):
  +0x00 pointer to the property name (UTF-8 C string), +0x10 u64 `PropertyFlags`, +0x32 u16
  member offset. Skip helper symbols ending in `_MetaData`, `_Inner`, `_KeyProp`, `_ValueProp`,
  `_SetBit`, `_Underlying`.
- **Property metadata:** symbol `..._NewProp_<Prop>_MetaData`: an array of (key pointer, value
  pointer) pairs of C strings, 16 bytes per pair (symbol size / 16). Skip `ModuleRelativePath`,
  `Comment`, `ToolTip` unless you want them.
- **Functions:** symbols `Z_Construct_UFunction_<Class>_<Func>_Statics::FuncParams`
  (FFunctionParams): +0x28 u32 `FunctionFlags`.
- **Struct metadata:** `Z_Construct_UScriptStruct_<Struct>_Statics::Struct_MetaDataParams`.
- Pointers are virtual addresses: file offset = `pe.get_offset_from_rva(va - ImageBase)`.

Flag tables (UE 5.x):

| EPropertyFlags | Name |
|---|---|
| 0x1 | Edit |
| 0x4 | BlueprintVisible |
| 0x10 | BlueprintReadOnly |
| 0x20 | Net |
| 0x80 | Parm |
| 0x400 | ReturnParm |
| 0x2000 | Transient |
| 0x10000 | DisableEditOnInstance |
| 0x80000 | InstancedReference |
| 0x1000000 | SaveGame |
| 0x10000000 | BlueprintAssignable (**not** 0x8000000, that is ReferenceParm) |
| 0x100000000000 | BlueprintCallable (delegates) |
| 0x200000000000 | BlueprintAuthorityOnly |
| 0x0010000000000000 / 0x0020... / 0x0040... | Public / Protected / Private (native access) |

| EFunctionFlags | Name |
|---|---|
| 0x400 | Native |
| 0x800 | Event |
| 0x2000 | Static |
| 0x20000 / 0x40000 / 0x80000 | Public / Private / Protected |
| 0x4000000 | BlueprintCallable |
| 0x8000000 | BlueprintEvent |
| 0x10000000 | BlueprintPure |
| 0x40000000 | Const |

## How to read the result

- A property is usable from Blueprints only with **BlueprintVisible**. Native **protected**
  BlueprintReadOnly properties are still readable from any Blueprint (the editor only refuses
  private ones).
- A function needs **BlueprintCallable** or **BlueprintPure**; BlueprintEvent marks
  overridable events. A C++ function without a FuncParams symbol is not a UFUNCTION: a pasted
  call to it is dropped silently.
- **BlueprintAssignable** = a dispatcher a Blueprint can bind. Native-only delegates (no
  property) cannot be bound.
- Only a class's **own** properties and functions are listed: run it on the parent classes
  too (the PDB reader's `members` shows the chain).
- For a full scan ("is there any route to X?") enumerate all `Z_Construct_UClass_*` and
  `Z_Construct_UFunction_*` symbols and filter by type names; a scan over ~2,800 UFUNCTIONs and
  ~16,600 UPROPERTYs runs in seconds.

## Pitfalls

- Read flags from the binary that matches what you test: the Modkit DLL for what the editor
  offers, the live exe for what the shipped game does.
- `BindWidget` metadata marks a widget the C++ expects in a widget Blueprint; that alone does
  not make it BlueprintVisible.

## Done when

- A property you can see in a Blueprint's context menu shows BlueprintVisible, and one the
  editor refuses does not.
- A known BlueprintCallable function and a known event show the right flags; a known
  dispatcher shows BlueprintAssignable.
