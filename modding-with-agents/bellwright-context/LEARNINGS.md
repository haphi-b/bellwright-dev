# Learnings

What works, what breaks and why. Each point was hit at least once in real mod work with the
public Modkit. Points marked *(code reading)* come from the game's code and were not tried
in game. Read the section for a topic before building or using a tool for it.

## 1. The Modkit and the mod format

- The Modkit is the game's Unreal editor (UE 5.7). There is **no C++** for mods: only
  Blueprints, widgets, data assets and what the game exposes to Blueprints.
- **One mod is active at a time.** It is chosen in a dialog at every Modkit start; "Select
  Mod" switches only after a restart. Mods are listed by **folder** name, not by title.
- **Mods are isolated in the Modkit.** Only the active mod's folder is in
  `Game\Content\Mods`; the others wait in `Game\Saved\Mods\<Folder>\Assets\...` and are swapped
  in on restart. So a mod can never reference another mod's assets (no shared base classes,
  interfaces or styles). Links between mods exist only at runtime, by convention: for example
  `MistBlueprintLibrary.GetAllBlueprintAssetsOfClass(NativeParent, "/Game/Mods/")` finds the
  classes of all enabled mods, and a class default's `ToolTipText` (BlueprintVisible) can
  carry text from one mod to another.
- `Game\Saved\Mods\<Folder>\modinfo.json` tracks the mod: `assetsToCook`, `createdAssets`,
  `modifiedAssets`, `assetHashes`, title, description, version.
  - **Any asset created while a mod is active joins that mod**, even outside `/Game/Mods`.
    Clean scratch assets with the Modkit closed: the content file, its copy under
    `Saved\Mods\<Mod>\Assets\...` and its modinfo lines (keep CRLF, no BOM).
  - **Opening any game asset** while a mod is active adds it to that mod's `assetHashes`
    (a baseline to detect edits). Browse game assets with a scratch mod active.
  - The Modkit rewrites modinfo.json from memory: edit it only with the Modkit closed.
- **Overriding a game asset** = open it with the mod active, edit, save: it lands in the
  mod's `modifiedAssets` and is shipped with it. Two mods overriding the same asset get a
  conflict in the Mods menu. Prefer runtime injection over overrides.
- `modDependencies` in modinfo does nothing useful (and has side effects). Set dependencies
  as Steam "Required items" by hand on the Workshop page.
- The game finds a **local** mod's package by substring: the first `.pak` under the game's
  Content folder whose path contains the mod name (case ignored), else the Workshop copy
  `<SteamId>.pak` *(code reading)*. A mod name that is part of another local pak's path can
  load the wrong package: give mods distinct names.
- **No own materials.** A mod's pak carries no shader code, so a new Material renders as the
  default material in game ("Missing shader resource" in the game log). Textures work.
- **Modkit Play (PIE)** runs `/Game/Mist/Maps/Dev/ThirdPersonExampleMap` with only the active
  mod, its log lines prefixed `PIE:`. It shares `%LOCALAPPDATA%\Bellwright\Saved` with the
  game and rewrote the game's mod save files and `Saved\Config\modloadorder.json` (other
  mods' entries dropped, load order rebuilt). Back these up before using Play.

## 2. Modkit Python (setup scripts)

- Enable the PythonScriptPlugin in `Bellwright.uproject` (ask the person first). Run a
  script from the Output Log's **Cmd** field: `py "<full path to script.py>"`.
- Editor Python **cannot place graph nodes**: graphs come in as paste text (`tools/08`).
  It can create assets, member variables, widgets in widget trees, and set class defaults
  (`set_editor_property` on the generated class's default object).
- `BlueprintEditorLibrary.add_member_variable` is **not idempotent**: every run adds
  `Name_0`, `Name_1`, ... Check whether the variable exists (on the compiled class default)
  before adding. There is no single-variable remove in the library;
  `remove_unused_variables` also removes variables other Blueprints read.
- **Float variables:** `get_basic_type_by_name("float"/"double"/"real")` gives no usable
  Float. Build the pin type instead: `t = unreal.EdGraphPinType();
  t.import_text('(PinCategory="real",PinSubCategory="double")')` (add `,ContainerType=Array`
  for an array). Any pin type can be built this way.
- **Never change a struct read from a game asset in place.** A struct from
  `get_editor_property` on a game class default is live game data; changing it marks the
  game package dirty, the next Save All saves it, and the Mod Manager lists it in the mod's
  `modifiedAssets` (an upload would ship the override). Copy first:
  `new = unreal.ScrollBoxStyle(); new.import_text(old.export_text())`. Check modinfo's
  `modifiedAssets` for `/Game/Mist/...` entries before every upload. "Restore Assets" in the
  Mod Manager took the entry out but did not restore the file; never file-copy the
  `_OriginalAsset` backup back. Repair a damaged Modkit file with "Verify" in the Epic
  Launcher.
- What Python cannot do in this Modkit: tick a widget's **Is Variable** (Python-made Buttons
  and Sliders are variables by default, texts and panels are not), fill **named slots**
  (`set_content_for_slot` does not exist), set a widget tree's **root widget** through the API
  (see `remote-execution/04` for a working memory write), build a brush `ImageSize`,
  `get_super_class` (use `MathLibrary.class_is_child_of`), set `bSelectable` on a class
  default so it sticks. `unreal.get_transient_package` does not exist; use
  `unreal.find_object(None, "/Engine/Transient")`.
- **Removing widgets:** `remove_from_parent` only detaches (the widget keeps the tree as its
  outer and is still found by path). Detach, then rename it into `/Engine/Transient` with a
  name nobody else uses.
- **Deleting assets from Python crashes the Modkit** (`EditorAssetLibrary.delete_asset` and
  force delete: widget Blueprints and Materials, several times). Let the person delete by hand.
- **Crash after setup scripts:** `EXCEPTION_ACCESS_VIOLATION` in
  `FPythonScriptPlugin::OnPreGarbageCollect` at the first garbage collection after a script
  (often the next compile). Partly understood. What helped: do everything inside a `main()`,
  end with Python's `gc.collect()`, read no class defaults of the mod's own classes, keep asset
  scripts and graph pastes as separate steps, never trigger Unreal's garbage collection from
  a script.
- Duplicating a native game widget into the mod and reparenting it to `UserWidget`
  (`BlueprintEditorLibrary.reparent_blueprint`) gives the same tree and look without native
  code. Python-made children then raise "did not get a GUID" ensures: harmless.
- **Headless runs** read assets without opening the editor:
  `UnrealEditor-Cmd.exe "<Modkit>\Game\Bellwright.uproject" -run=pythonscript -script="<file>"`.
  Their log goes to `<Modkit>\Game\Saved\Logs\`. No editor opens, so nothing lands in a
  mod's `assetHashes`. Widget trees: load the widget Blueprint, then iterate
  `unreal.ObjectIterator(unreal.Widget)` over path names containing `:WidgetTree.`; canvas
  slots via `slot.layout_data`. Some property names are missing from `dir()`: take them from
  the PDB (`tools/05`).

## 3. Graph pastes

Paste text (T3D) is how graphs get into Blueprints. Most of these failures are **silent**: the
paste works, the compile is clean, and the node is missing or wrong in game.

- **A call to a custom event of another Blueprint that does not have it yet is dropped
  silently.** Paste the Blueprint that defines new events first (callee first). Re-pasting a
  Blueprint whose events another one calls breaks the caller's call nodes in the cook ("Could
  not find a function named ...", "In use pin <Unnamed>"): paste the caller again afterwards.
- A call of a custom event pasted **together with** that event opens the "function references
  could not be resolved" (Fix Self Context) window: choose **Do Nothing**, then Refresh All
  Nodes. Without the refresh: compile error "In use pin <Unnamed> no longer exists".
- **Paste into an empty graph.** A pasted BeginPlay next to an existing one becomes a custom
  event. Ctrl+A, Delete first.
- **Bool defaults:** a typed `false` on a bool pin can arrive as `true`. Wire a literal bool
  node instead. The same for enum defaults in Make Struct nodes: wire an enum literal.
  After pasting, check the saved pin defaults.
- **By-reference inputs** (for example `const FName& InKey`) need a wired node; a typed
  default fails the compile ("must have an input wired").
- **Class pin defaults resolve only for loaded classes.** A default naming a new, never
  opened widget class arrives empty: open (load) the asset once, paste again.
- Not pasteable or dropped: pure casts (`bIsPureCast` is ignored: use exec casts); a plain
  `AActor::AddComponentByClass` call (use `K2Node_AddComponentByClass`); plain calls of
  BlueprintInternalUseOnly functions (`SetBoolPropertyByName` ...); `GetWidgetFromName`
  (not a Blueprint function in this build).
- `K2Node_CallArrayFunction` only for the wildcard `Array_*` functions. An ordinary function
  with an array parameter generated as one compiles and cooks, then stops the exec chain at
  runtime. Generate it as a plain call.
- Nodes with exec pins in this engine: **Get Actor Of Class** and **Does Save Game Exist**.
  Generated as pure nodes they are pruned at compile ("pruned because its Exec pin is not
  connected").
- Pure nodes are evaluated again for every consumer: a value computed from a variable and then
  stored into it reads the new state at the next consumer. Use it before the store.
- `\n` inside a quoted DefaultValue is unescaped; `\"` must be escaped by hand.
- Struct paths: `FInputChord` is `/Script/Slate.InputChord`, `FAnchors` is
  `/Script/Slate.Anchors` (a wrong module gives "<unknown struct>").
- If Refresh All Nodes and a second paste still leave errors: Content Browser, Asset Actions,
  **Reload** (back to the saved file), Ctrl+A, Delete, Compile the empty graph, paste (Do
  Nothing, refresh), Compile, Save.
- **If Save All will not save after a fix** (asset not marked changed): deploy anyway. The
  cook loads the saved package fresh and compiles it again.
- Compile **before** Save All: a save right before a compile keeps the old bytecode.
- Avoid calling the Blueprint's own custom events from pasted code where you can (a Dirty
  flag checked in Tick is more robust); calls of own events were the most fragile part.
- Widget walks: `GetChildAt` returns a plain `Widget`, so `GetChildAt(GetChildAt(...))` does
  not compile. Go up from a variable (`GetParent` returns a PanelWidget) and only one step
  down, or cast the child to `PanelWidget` first.

## 4. Game API facts that shape every mod

- **Code entry:** Blueprint subclasses of `AMistModLogicActor` are spawned by the game mode's
  BeginPlay, **on the host only**. `UMistModActorSpawnHandler` runs per actor class on all
  machines. The logic actor is a plain actor, spawned on every load and never saved.
- **The shipping game logs no Blueprint runtime errors.** `PrintString` with "Print to Log"
  is kept in the shipping game and lands in the game log as `LogBlueprintUserMessages:
  [<object>] <text>`. Debug through that, or through HUD text.
- **Data in the world save:** `AMistWorldDataHolder` Set/Get/Has/RemoveTalkKeyValue (FName
  key, FString value) is saved with the world (works in game). It has no "list keys": keep one
  key per mod holding a snapshot rebuilt whole at each write. `SaveGameToSlot` files are
  global across all saves (fine for view preferences). A persister component on the logic
  actor is lost (the actor is never saved).
- **Native protected `BlueprintReadOnly` properties are readable from any Blueprint**; the
  editor only refuses private ones. Whether something is reachable at all: `tools/06`.
- `GetAllWidgetsOfClass` with `TopLevelOnly = false` returns nested widgets too, but a pasted
  `false` default may arrive as `true` (section 3): then only viewport widgets come back.
- Screens: `AMistPlayerController.UIManager` has `OnScreenOpened` / `OnScreenClosed`
  (BlueprintAssignable); there is no Blueprint route to open a custom `UMistUIScreen`. Screens
  are pooled and can exist twice (a second inventory screen): always work from the screen
  instance that was opened, never cache another screen's widgets.
- `MistBlueprintLibrary.OpenCustomPopup` opens the game's own text popup (also on co-op
  clients); `AddHudInfoLog` / `AddHudWarningLog` / `AddHudErrorLog` / `AddHudMessage` show HUD
  notifications.
- A mod widget with keyboard focus that returns Handled in `On Key Down` keeps ESC for
  itself. The game pauses with `SetGamePaused` (not as a multiplayer server).
- `UUserWidget::SetPositionInViewport` and `SetDesiredSizeInViewport` reset the viewport
  anchors to (0,0): call `SetAnchorsInViewport` after them.
- Mist buttons: OnClicked and friends are native-only delegates; tab buttons and tab content
  are fixed designer items (no tabs added at runtime). Protected bound widgets are still
  reachable by walking the tree from a public widget variable (`GetParent`, `GetChildAt`).
- Engine font `/Engine/EngineFonts/DroidSansMono` ships with the game (monospaced text); a
  read-only MultiLineEditableText gives selectable, copyable text.
- A building's settlement, a settlement's player-given name and NPC names are **not**
  readable from Blueprint (no BlueprintVisible property, no UFUNCTION) *(full reflection
  scans)*. Screen texts are: `UWidget::GetAccessibleSummaryText` collects the texts of a
  widget's child text blocks. Check reachability per property before planning a feature.
- Cheat console commands only check that the caller has a Mist player state, not the
  `-cheats` flag; their process globals (instant construction, free research, crafting
  multipliers) survive loading a save until the game restarts.

## 5. Cook, pack, install

- The Mod Manager's **Cook and Package** first cooks the whole game (one to two hours, about
  50 GB of memory commit; it crashed out of memory twice). An unfinished cook leaves an empty
  package and the game says "Cannot mount mod". Cook headless instead (`tools/02`).
- **Always cook all of the mod's packages in one `-PACKAGE` list.** Cooking only the changed
  ones leaves only those in the project store, and the pack then holds just them: the mod
  loses its other assets. Check the pack log's `Input: N Packages` against the number of
  package lines before installing.
- Swapping the active mod drops the other mods' cooked packages: cook a mod while it is the
  active one.
- The headless cook works with the Modkit open, as long as the assets are saved.
- A new mod's 381-byte `.pak` + `.sig` (an empty pak with an encrypted index) is normal; the
  game needs the pair next to `.utoc/.ucas`.
- The `.ucas` size is padded: the same file size after a change is normal.
- Editing the game's `Saved\Config\Windows\Game.ini` has no effect (the game rewrites it).

## 6. Logs and checking

- Game and Modkit share `%LOCALAPPDATA%\Bellwright\Saved\Logs`. Whichever starts first writes
  `Bellwright.log`, the second `Bellwright_2.log` (not a rolling log). The Modkit's is the one
  whose first lines name `UnrealEditor` (the game's name `BellwrightGame-Win64-Shipping.exe`).
- Check after each batch: `LogPython: Error` (tracebacks follow on unstamped lines),
  `[Compiler]` errors and warnings (`[AssetLog]`), `LogFileHelpers: Saving Package:` for the
  touched packages, crash markers (`Unhandled Exception`, `EXCEPTION_ACCESS_VIOLATION`,
  `Fatal error`, `Assertion failed`), and the mod's own prefixed lines.
- Upload results: `%LOCALAPPDATA%\Bellwright\Saved\Logs\steamhelper.log` (every Workshop call
  of the Mod Manager: title, description, visibility, progress, EResult; visibility 0 =
  Public, 2 = Private, 3 = Unlisted).

## 7. Reading game data

- **Uncooked Modkit assets are the easy source**: properties are stored with names and types,
  so a mod's baked data (item lists, categories, class lists) can be read offline (`tools/04`)
  or headless (`tools/03`).
- **Being in the game's files proves nothing**: unused content ships too. Whether an item or
  class is used in game needs a data link (a menu entry, a research, a parent that uses it) or
  an in-game check.
- The Modkit's content is large (hundreds of thousands of packages). A full byte scan over all
  `.uasset` files takes minutes: filter by folder first and cache results.
- Path traps: `/Game` versus `/Game/` (a resolver that strips the prefix badly gives an empty
  folder and silently finds nothing). Test every resolver on a known asset.
- Display texts: use the game's own texts (NSLOCTEXT in code, text properties in assets),
  never folder or asset names (the folder `Happiness` is "Morale" in game).

## 8. Native code

- Closed-looking mechanics (formulas, timers, radii) are C++ in the game module. The Modkit's
  `UnrealEditor-Mist.dll` exports about 100k mangled function names; its PDB names the rest
  and gives every class layout. The live exe's PDB works too (no function sizes, more
  inlining, newer build).
- Hard-coded constants (floats in the code) cannot be changed by a mod; values in
  UPROPERTYs set per placed actor can only be changed with a map change.
- Strings shown in the UI (UTF-16 in the binary) lead to the code that uses them through
  rip-relative `lea` cross-references.
- Do not name your own scripts after Python standard modules (`dis.py`, `pdb.py`, ...) when
  other scripts import the standard ones.
- Engine behaviour: Epic's engine source on GitHub (needs an Epic-linked GitHub account) is
  easier than disassembly; the engine DLLs' PDBs cover the rest.
- **State the source of every finding**: which binary (Modkit DLL or live exe), and whether
  it was tested in game.

## 9. Testing

- Bundle: several features, their tests and diagnostic log lines in one deploy. Remove
  diagnostic lines once a feature works.
- Use a separate **test mod** for experiments (scratch Blueprints, probes); never experiment
  in a real mod's assets.
- For layout questions measure first (screenshot pixel rows, the Widget Reflector) before
  changing anything. A Button's child slot has a default padding of 4/2, and default values
  never show in a T3D export: read slot paddings in the Modkit before blaming another widget.
- Moving outlines (hover lines) smear with frame generation: prefer fills without outlines.

## 10. Publishing

- Release order: deploy locally and test; the person edits title/description/version in the
  Modkit and uploads from the Mod Manager; then **redeploy**, so the installed copy's
  modinfo.json matches the Modkit; snapshot the mod's Modkit files into your repository; then
  commit.
- Until a mod's first upload the Mod Manager's Uploading tab resets fields (category,
  visibility, change notes) to defaults: check them right before uploading.
- Title and description reach Steam only with the upload panel's **overwrite** checkbox
  ticked; otherwise the Workshop page keeps its old ones. The in-game Mods list shows
  modinfo's `title`, never the folder name.
- Thumbnail: "Select Thumbnail Image" copies it to `Saved\Mods\<Folder>\thumbnail.png`
  (PNG/JPG under 1 MB). Workshop images: keep each under 2 MB.
- **Every upload also uploads a zip of the mod's source assets.** Another Modkit user gets
  all original assets with **Import Mod**. So: no secrets, names or private notes inside
  assets, and example mods for other modders need no separate source release.
- Don't subscribe to your own Workshop mods while developing; keep the local copy in
  `<Game>\Content\Mods`.
