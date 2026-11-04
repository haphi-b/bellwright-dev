# 02 Graph export and compare

## Goal

- `export <asset> [out.t3d]`: write a Blueprint's graphs as T3D text, every node with its pins,
  links and defaults, as the editor holds them. This is the only reliable way for the agent to
  see how a saved graph is really wired (a string search in the `.uasset` shows names only).
- `compare <generated.t3d> <exported.t3d> [--graph EventGraph]`: check that a paste arrived as
  generated.

## Needs

The remote client (`01`). The compare runs in the global Python, standard library only.

## Method

**Export** (runs in the Modkit):

```python
bp = unreal.load_asset(PARAMS["asset"])          # None -> print ABORT and stop (crash rule)
task = unreal.AssetExportTask()
task.object, task.filename = bp, PARAMS["out"]
task.automated, task.prompt, task.replace_identical = True, False, True
task.exporter = unreal.ObjectExporterT3D()
print("exported: %s" % unreal.Exporter.run_asset_export_task(task))
```

**Reading the export:**
- Read bytes; a UTF-16 BOM means UTF-16 (the asset holds non-ASCII text), else UTF-8.
- Each object starts with `Begin Object Class=... Name="..." ExportPath="..."` and ends with
  `End Object`. A node of graph G has `:G.` in its export path.
- **Removed nodes stay in the export until garbage collection** (the export goes by outer).
  The graph object itself lists its live nodes as `Nodes(i)="...'<path>'"`: count only those.
- Pins: `CustomProperties Pin (PinId=...,PinName="...",...,LinkedTo=(<node> <pin id>,...),...)`.

**Compare:** node names and GUIDs differ after a paste, so match nodes by **what they are**:
the node class plus its member (`FunctionReference`, `EventReference`, `VariableReference`,
`DelegateReference` `MemberName`, or `CustomFunctionName`). Match links by (node kind and
member, pin name) on both ends. Report missing and extra nodes and links per kind.

## Pitfalls

- Default values that equal the class default never show in a T3D export (for example a
  Button slot's padding 4/2): an export is not the place to check defaults of widget slots.
- A pin default typed in the generator can be missing after the paste (bools, enums): compare
  `DefaultValue` too where it matters.
- Custom events whose names changed (`KeyChosen` became `CustomEvent`) mean the paste went
  wrong (`03`): check every `CustomFunctionName` of the generated text is in the export.

## Done when

- An export of a Blueprint the person pasted by hand compares equal to its generated text
  (same node count and link ends).
- A deliberately removed node shows up as missing.
