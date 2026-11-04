# 04 Editor internals via ctypes

## Goal

Three hand steps that Python cannot do, done through exported editor functions or a memory
write. They run inside the Modkit, so they work from a remote call and also from a `py "..."`
line in the Output Log. Same calling technique as `03` (mangled names, object addresses from
`repr()`).

Treat each as fragile: test it in a test mod first, and verify the result with an export (`02`)
or after a Modkit restart.

## A. Wire a function's entry node

After pasting a body into a function or override graph, its `K2Node_FunctionEntry` must be wired
as by hand:

1. Export the Blueprint (`02`) and read the graph's live nodes with their pins.
2. Plan the links: the entry's exec output (`then`) to the **one** pasted node whose exec input
   is free (zero or several: report, the person wires it); each non-exec entry parameter to the
   free inputs (not linked, no default, not hidden, not `self`) of the same pin type.
3. In the Modkit, per link: find both nodes (`unreal.find_object(None, <graph path> + "." +
   <node name>)`), find the pins with `UEdGraphNode::FindPin(const TCHAR* name,
   EEdGraphPinDirection)` (in `UnrealEditor-Engine.dll`; direction 1 = output, 0 = input; pass
   the name as `c_wchar_p`), connect with `UEdGraphSchema_K2::TryCreateConnection(UEdGraphPin*,
   UEdGraphPin*)` (in `UnrealEditor-BlueprintGraph.dll`) called on the schema's default object
   (`unreal.get_default_object(unreal.load_class(None,
   "/Script/BlueprintGraph.EdGraphSchema_K2"))`): it runs the editor's own type checks.
4. Compile, check, save.

Still by hand: creating an override (My Blueprint > Functions > Override), function inputs, the
Pure tick. `BlueprintEditorLibrary.add_function_graph` makes a plain function.

## B. Set a widget tree's root widget

The API cannot set `WidgetTree.RootWidget` (not exposed, no setter, the factory gives no root).
In this Modkit it sits at **offset 0x38 of `UWidgetTree`** (measured in two saved widgets; check
with the PDB reader's `members UWidgetTree` before trusting it after an update).

1. Create the widget Blueprint, find its `WidgetTree` object, make sure the root is empty.
2. `tree.modify()`, `new_object` the root panel (for example a CanvasPanel) into the tree.
3. Write the panel's address (from its `repr`) as a `c_uint64` at the tree's address + 0x38.
4. Compile, save. The export (`02`) shows `RootWidget`, and after a Modkit restart the Designer
   shows the hierarchy.

## C. Remove one member variable

`BlueprintEditorLibrary` has no single-variable remove (`remove_unused_variables` also drops
variables other Blueprints read). Call `FBlueprintEditorUtils::RemoveMemberVariable(UBlueprint*,
FName)`. An `FName` is 12 bytes in this editor; take the bytes of a real one from a transient
object's `NamePrivate` member (offset 0x18 in UObject; check with the PDB reader) after naming
that object with the variable's name, and pass a pointer to the 12 bytes.

## Pitfalls

- Every address and offset here is build-specific. After a Modkit update re-check offsets with
  the PDB reader (`../tools/05`) and the mangled names with the export list.
- A wrong pointer is a crash, not an exception. Never pass None or a stale object.
- Verify every result from outside (an export, a restart), not from the call's return value
  alone.

## Done when

- A: a pasted override body compiles clean with the entry wired, identical to a hand-wired one
  in the export.
- B: a script-made widget Blueprint shows its root in the Designer after a Modkit restart.
- C: one variable is gone, all others and every graph using them unchanged.
