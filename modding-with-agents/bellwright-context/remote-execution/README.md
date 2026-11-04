# Remote execution

These tools let the agent run Python inside the **open** Modkit from its own shell: run setup
scripts, export Blueprint graphs as text, and paste generated graphs without the person's
hands. The build loop then shrinks to: the agent pastes and checks, the person tests in game.

Build the tools in `../tools/` first; these extend them.

## Before you enable it

- **What it opens:** Unreal's Python remote execution listens on the local machine only
  (multicast with TTL 0, bound to 127.0.0.1), but **any local process** can then run code in the
  editor, with the editor's rights. Only enable it on a machine you trust, and switch it off
  when you don't need it.
- **What it risks:** the paste tool (`03`) and the helpers in `04` call editor functions that
  Blueprints and Python don't expose, through `ctypes`. Wrong pointers or arguments end the
  Modkit at once (an engine assertion is fatal). Unsaved work is lost; saved assets stay as
  they were, as long as the tools save only after their checks. Follow the crash rules below.
- The person decides. Ask before changing the Modkit's config.

## Enabling

Add to `<Modkit>\Game\Config\DefaultEngine.ini`, then restart the Modkit:

```ini
[/Script/PythonScriptPlugin.PythonScriptPluginSettings]
bRemoteExecution=True
```

The PythonScriptPlugin must be enabled in `Bellwright.uproject` (as for `../tools/03`).

## Files

| # | Tool | Purpose |
|---|---|---|
| 01 | Remote client | Run a script file in the open Modkit and get its output back |
| 02 | Graph export and compare | A Blueprint's real graph as text, and a check that it matches the generated one |
| 03 | Automatic paste | Remove a graph's nodes, import the generated text, refresh, compile, check, save |
| 04 | Editor internals via ctypes | Function-graph wiring, a widget tree's root, removing one variable |

## Crash rules (each one ended a Modkit session)

- **Never pass a failed load on.** `unreal.load_asset` returns None for a wrong path; an
  export task with no object is a fatal assertion. Check every object before handing it to the
  engine.
- **Undo Git Bash's path rewriting** of `/Game/...` and `/Engine/...` arguments
  (`C:/Program Files/Git/Game/...`): a rewritten engine path loaded nothing, and the export of
  nothing crashed the Modkit.
- **Never rename an object onto a name that is taken** (a fatal error in `UObject::Rename`).
  When moving removed objects into `/Engine/Transient`, give each a name that cannot exist there
  yet (for example with a run stamp in it).
- **Never call Unreal's garbage collection from remote Python** (the `OnPreGarbageCollect`
  crash), and never delete widget Blueprints from Python (crashed in the thumbnail renderer
  twice; actor Blueprints deleted fine, but let the person delete by hand anyway).
- **An unattended script cancels modal windows**, and with them the action that opened them
  (log: "A modal window tried to take control while running in unattended script mode"). The
  editor's paste opens the Fix Self Context window: that is why `03` imports the text below the
  paste instead of calling the paste.
- **Stop when other packages are unsaved.** The tools save only their own asset; a check for
  other dirty packages first keeps the person's unsaved work out of the way.
- **Save only after checks:** an export shows every node and event name, and the log shows no
  `[Compiler]` error for the asset. Then a crash or a bad paste never reaches the file on disk.
- Experiment in a **test mod**, never in a real mod's assets.
