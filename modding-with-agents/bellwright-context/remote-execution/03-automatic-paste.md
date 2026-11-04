# 03 Automatic paste

## Goal

`paste <file.t3d> --asset /Game/Mods/<Mod>/<Blueprint> [--graph EventGraph] [--save]`: do what
the person does by hand (Ctrl+A, Delete, Ctrl+V, Do Nothing, Refresh All Nodes, Compile, Save),
then prove the result before saving. With `--graph <function>` paste into an existing function
or override and wire its entry node.

## Needs

The remote client (`01`), the export and compare (`02`), the log reader (`../tools/01`), a graph
generator (`../tools/08`). Inside the Modkit: `ctypes` calls into exported editor functions
(the Python API has no paste).

## Method

**Calling an exported editor function from Modkit Python:**
- Function pointer: `kernel32.GetModuleHandleW("UnrealEditor-UnrealEd.dll")` (or
  `UnrealEditor-Engine.dll`, `UnrealEditor-BlueprintGraph.dll`), then `GetProcAddress` with the
  **mangled** C++ name (the PDB reader's export list or `syms` gives it; set
  `restype`/`argtypes` to `c_void_p` for both kernel32 calls). Wrap with
  `ctypes.CFUNCTYPE(restype, *argtypes)`.
- Object pointer: the hex address in the object's `repr()` (`<Object '...' (0x000001F2...)>`).
- An `FString` argument: 16 bytes = `TCHAR* Data`, `int32 Num` (length + 1, with the
  terminator), `int32 Max`; point Data at a `ctypes.create_unicode_buffer(text)`; pass the
  struct's address.

**The flow (two remote calls, then checks):**

1. **Prepare** (call 1): stop with `ABORT` if other packages are dirty
   (`EditorLoadingAndSavingUtils.get_dirty_content_packages()` +
   `get_dirty_map_packages()`); load the Blueprint; find the graph
   (`BlueprintEditorLibrary.find_event_graph` / `find_graph`); open and focus it:
   `FKismetEditorUtilities::BringKismetToFocusAttentionOnObject(const UObject*, bool)`. Print
   `READY`.
2. **Paste** (call 2), with the text in a temp file:
   - `FEdGraphUtilities::CanImportNodesFromText(const UEdGraph*, const FString&)`: false →
     ABORT, nothing touched.
   - Remove the old nodes: every `EdGraphNode` from `unreal.ObjectIterator(unreal.EdGraphNode)`
     whose outer is the graph (`UEdGraph.Nodes` is protected), except a function graph's
     `K2Node_FunctionEntry`, with `FBlueprintEditorUtils::RemoveNode(UBlueprint*,
     UEdGraphNode*, bool)`. Then rename each removed node into `/Engine/Transient` under a name
     that cannot exist yet: removed nodes keep the graph as outer until garbage collection, and a
     second paste would otherwise "remove" them again.
   - Event graph only: `FBlueprintEditorUtils::MarkBlueprintAsStructurallyModified(UBlueprint*)`
     (what the editor's Delete does), so the skeleton class drops the removed events and the
     imported custom events keep their names. **No compile here.**
   - Import: `FEdGraphUtilities::ImportNodesFromText(UEdGraph*, const FString&,
     TSet<UEdGraphNode*>&)`, with an empty, zeroed 256-byte buffer as the set. This is the
     editor's paste **without** the Fix Self Context window (which an unattended script would
     cancel together with the paste); by hand the answer was always Do Nothing, which is
     exactly this.
   - `UEdGraph::NotifyGraphChanged()` (in `UnrealEditor-Engine.dll`), or the open graph view
     stays empty.
   - `MarkBlueprintAsStructurallyModified` again, then
     `FBlueprintEditorUtils::RefreshAllNodes(UBlueprint*)` (calls imported before their events
     existed in the class lose their pins otherwise: dozens of "In use pin ... no longer exists"
     errors), then `BlueprintEditorLibrary.compile_blueprint`. Print `compiled`.
3. **Check** (in the shell): export the Blueprint (`02`); the graph's live node count must equal
   the number of top-level `Begin Object` blocks in the paste text, and every
   `CustomFunctionName` of the text must be in the export; the Modkit log since the paste must
   have no `Error: [AssetLog] ... <Asset>.uasset ... [Compiler]` line.
4. **Save** only if all checks pass:
   `EditorAssetLibrary.save_loaded_asset(unreal.load_asset(asset), False)`. Otherwise ABORT and
   leave the Blueprint unsaved in the Modkit (the file on disk stays the last good one).
5. Print the log summary (`../tools/01`).

**Function graphs** (`--graph <function or override>`): the graph must exist. After the paste,
wire the entry node as by hand: its exec output to the one pasted node with a free exec input,
and each parameter to free inputs of the same type (no link, no default, not `self`). Details in
`04`. In a function graph do not compile between removing and pasting: an override compiled
without its result node keeps "different signature" errors.

## Pitfalls

- Compiling right after removing the nodes (instead of `MarkBlueprintAsStructurallyModified`)
  renames pasted custom events (`KeyChosen` → `CustomEvent`).
- The old flow "remove, compile, paste via `PasteNodesHere`" opened the Fix Self Context window,
  the unattended script cancelled it with the whole paste, and an **empty graph was saved**.
  That is why the checks come before every save.
- Keeping the events on the class instead (not removing first) renames all pasted events.
- Paste order across Blueprints still matters (callee first, `LEARNINGS.md` section 3).
- The clipboard is not needed in this flow: hand the text over as a file.

## Done when

- A large graph (hundreds of nodes, dozens of custom events) pastes, compiles clean, compares
  equal to the generated text (`02`), saves, and works in game.
- A paste with a deliberate error (an unknown function) is refused before saving, and the asset
  on disk is unchanged.
