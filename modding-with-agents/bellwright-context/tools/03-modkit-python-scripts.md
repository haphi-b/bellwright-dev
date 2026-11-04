# 03 Modkit Python scripts

## Goal

Two kinds of scripts that run inside the Modkit's own Python (the `unreal` module):

1. **Setup scripts** the person runs in the open Modkit. They create and change the mod's
   assets: Blueprints, member variables, widget Blueprints and their trees, class defaults.
   A mod can then be rebuilt from text, step by step, instead of from many clicks.
2. **Headless read scripts** the agent runs itself, without an open editor, to read assets:
   class defaults, widget trees, colours, styles.

## Needs

The PythonScriptPlugin enabled in `<Modkit>\Game\Bellwright.uproject` (ask the person before
changing that file). Nothing from pip: the Modkit brings its own Python.

## Method

**Setup scripts (run by the person):**

- The person runs one line in the Output Log's **Cmd** field: `py "<full path>\setup.py"`.
  Give each such line its own code block. A plain `python ...` line does not work there.
- Make every script **idempotent**: check before creating (asset exists? variable exists on
  the compiled class? widget with that name in the tree?), so a second run changes nothing.
  `add_member_variable` is not idempotent by itself (`LEARNINGS.md` section 2).
- Useful calls: `unreal.AssetToolsHelpers.get_asset_tools().create_asset(...)` with a
  Blueprint or widget Blueprint factory, `unreal.BlueprintEditorLibrary` (add_member_variable,
  compile_blueprint, reparent_blueprint, find_event_graph, find_graph, add_function_graph),
  `unreal.EditorAssetLibrary` (load_asset, save_loaded_asset; **not** delete_asset),
  `unreal.get_default_object(generated_class)` + `set_editor_property` for class defaults,
  `unreal.new_object(WidgetClass, outer=widget_tree, name=...)` and the panel's `add_child`
  / `add_child_to_canvas` for widget trees.
- Pin types for variables: build any type with
  `t = unreal.EdGraphPinType(); t.import_text('(PinCategory="real",PinSubCategory="double")')`.
- Copy game structs before changing them: `new.import_text(old.export_text())` on a fresh
  instance of the struct type.
- Log with a unique prefix (`MYMOD-OPS: created X`, `MYMOD-OPS: done, 3 created, 5 kept`) so
  the log reader (`01`) can pick the lines out. Report anything the script could not do as
  a hand step in the chat, not as a log warning for the person.
- Structure: everything in a `main()`, Python's `gc.collect()` at the end, no reads of the
  mod's own class defaults, and asset scripts separate from graph pastes (the Modkit crashed
  in `OnPreGarbageCollect` after scripts that did not follow this).
- Hand steps that remain (Python cannot do them): tick **Is Variable** on texts and panels,
  fill **named slots**, set a widget tree's **root widget** (or see `remote-execution/04`),
  create function **overrides**, function inputs and the Pure tick, delete assets.

**Headless read scripts (run by the agent):**

```text
<Modkit>\Engine\Binaries\Win64\UnrealEditor-Cmd.exe "<Modkit>\Game\Bellwright.uproject"
  -run=pythonscript -script="<full path to read.py>"
```

- Write results to a JSON file (the console output is long); the run's log is in
  `<Modkit>\Game\Saved\Logs\`.
- Widget trees: load the widget Blueprint, then iterate `unreal.ObjectIterator(unreal.Widget)`
  and keep objects whose path name contains `<asset path>:WidgetTree.`; read `slot` and
  `slot.layout_data` for canvas positions.
- Class defaults: `unreal.get_default_object(unreal.load_class(None, "/Game/...X.X_C"))`,
  then `get_editor_property("Name")`. Some property names are not in `dir()`; take the names
  from the PDB or the reflection reader (`05`, `06`). Colours come back linear: convert to
  sRGB for display.

## Pitfalls

- Never `delete_asset` or force-delete from Python (crashes, `LEARNINGS.md` section 2).
- A struct from `get_editor_property` on a **game** class is live game data: changing it in
  place makes the game asset part of the mod.
- `remove_from_parent` does not remove a widget for good (detach, then rename it into
  `/Engine/Transient` under a name nobody uses).
- Assets created by a script join the **active** mod: check which mod is active before the
  person runs a script.
- Python-made widgets raise "did not get a GUID" ensures: harmless.

## Done when

- Running the setup script twice in a row creates everything once and logs "kept" the second
  time, with no `LogPython: Error`.
- A headless read of a known widget Blueprint lists its widgets with their slots, and a known
  class default value matches what the editor's Details panel shows.
