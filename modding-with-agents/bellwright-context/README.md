# Bellwright context for a coding agent

This folder is written for an AI coding agent (any agent, any vendor) that helps a person
mod Bellwright with the public Bellwright Modkit and read data from the game. Hand this
folder to your agent. Read this file first, then the files it points to before you build
or use a tool.

It contains **no tool code** (only a few lines where an API call is easier to show than to
describe). It describes tools that already work for one modding setup:
what each tool does, how it works, the traps we hit, and how to tell when yours works. Your
agent writes its own tools from it, in its own style, for its own setup.

Everything here was checked against the **public** Modkit (UE 5.7.4, game module
`UnrealEditor-Mist.dll` dated 2026-08-17) and the public Steam game of September/October 2026.
Game updates move offsets, names and file layouts: re-check anything that depends on them.

## Files

| File | What it is |
|---|---|
| `README.md` | This overview: setup, the two tool sets, the order to build them, the working rules |
| `LEARNINGS.md` | The most valuable part: what works, what breaks and why, grouped by topic. Read it before using any tool |
| `tools/` | Tools that need **no** remote execution (safe default) |
| `remote-execution/` | Tools that drive the running Modkit from the agent's shell. Only if the person enables remote execution |

Each tool brief has the same parts: **Goal**, **Needs**, **Method**, **Pitfalls**, **Done when**.

## Environment

- **Windows.** Several tools call Windows DLLs (dbghelp.dll, the Modkit's editor DLLs).
- **The public Bellwright Modkit** (Epic Games Launcher, about 134 GB). Default folder
  `C:\Program Files\Epic Games\BellwrightModkit`. Let the tools take it from an environment
  variable (for example `BW_MODKIT`) so a second install or another drive works too.
- **The Steam game.** Default folder
  `C:\Program Files (x86)\Steam\steamapps\common\Bellwright\Bellwright` (make it configurable
  too, for example `BW_GAME`).
- **Python 3.14** (what the tools were built and run with; older versions were not checked),
  installed globally, plus these packages:

  ```bash
  python -m pip install pefile==2024.8.26 capstone==5.0.9 numpy==2.5.2
  ```

  | Package | Used by |
  |---|---|
  | `pefile` | PDB reader, reflection reader, native code analysis (PE sections, addresses) |
  | `capstone` | native code analysis (x64 disassembly) |
  | `numpy` | native code analysis (fast byte scans over the game module: call cross-references) |

  Everything else is the standard library. Scripts that run **inside** the Modkit use the
  Modkit's own embedded Python and its `unreal` module, not the global Python.
- **PowerShell** for the cook and pack commands. Git Bash rewrites arguments that start with
  `/Game/...` or `/Engine/...` into Windows paths (`C:/Program Files/Git/Game/...`); either run
  those from PowerShell, set `MSYS_NO_PATHCONV=1`, or undo the rewrite in your tool.

### Where things are

| What | Where |
|---|---|
| Modkit content (uncooked assets) | `<Modkit>\Game\Content\...` (`/Game/X/Y` = `Content\X\Y.uasset`) |
| Game module + debug symbols (Modkit) | `<Modkit>\Game\Binaries\Win64\UnrealEditor-Mist.dll` + `.pdb` |
| Engine DLLs + debug symbols | `<Modkit>\Engine\Binaries\Win64\*.dll` + `.pdb` |
| Game exe + debug symbols (live game) | `<Game>\Binaries\Win64\BellwrightGame-Win64-Shipping.exe` + `.pdb` |
| A mod's Modkit files | `<Modkit>\Game\Content\Mods\<Folder>` (only the active mod), `<Modkit>\Game\Saved\Mods\<Folder>\` (modinfo.json, Pak, the other mods' assets) |
| Installed local mods | `<Game>\Content\Mods\<Folder>\` |
| Logs (game and open Modkit) | `%LOCALAPPDATA%\Bellwright\Saved\Logs\Bellwright.log` / `Bellwright_2.log` |
| Logs of headless Modkit runs | `<Modkit>\Game\Saved\Logs\` |
| Mod save files (SaveGameToSlot), key bindings | `%LOCALAPPDATA%\Bellwright\Saved\SaveGames\*.sav` |
| Official modding wiki | `modding.playbellwright.com` (its TLS certificate was expired at times: `curl -k`) |

## The two tool sets

**`tools/` (no remote execution).** The agent works with files and command lines; the person
runs scripts inside the Modkit and pastes graphs by hand.

| # | Tool | Purpose |
|---|---|---|
| 01 | Modkit log reader | What the Modkit did since the last check: Python errors, compile errors, saves, crashes, the mod's own lines |
| 02 | Cook, pack, install | Build one mod headless in about a minute (the Mod Manager button cooks the whole game first) |
| 03 | Modkit Python scripts | Setup scripts the person runs in the Output Log, and headless runs that read assets |
| 04 | Uncooked asset reader | Game data to bake into a mod (class defaults, DataTables, asset registry tags) straight from `.uasset` files |
| 05 | PDB reader | Function names, class layouts, member offsets, enums of the game's C++ |
| 06 | Reflection reader | What a Blueprint can see, call or bind, without opening the editor |
| 07 | Native code analysis | Read the C++ logic behind a mechanic (disassembly guided by the PDB) |
| 08 | Graph generator | Write Blueprint graphs as paste text, then paste them by hand |

**`remote-execution/`.** Adds a client that runs Python in the open Modkit from the shell, a
graph export + compare, and a fully automatic graph paste. It saves the person most hand
steps, but it lets any local process run code in the editor and its paste calls into editor
internals can crash the Modkit. Read `remote-execution/README.md` before deciding.

### Order to build

1. `01` log reader and `02` cook/pack/install: the mod build loop works with these alone.
2. `05` PDB reader, then `06` reflection reader: the answer to "can a mod do X?" starts here.
3. `03` Modkit Python scripts and `08` graph generator: mods built from text instead of clicks.
4. `04` asset reader and `07` native analysis: game data and mechanics, as a mod needs them.
5. Optionally `remote-execution/`.

## The build loop for a mod (without remote execution)

1. The agent writes a **setup script** (assets, variables, widget trees, defaults) and a
   **graph generator** (paste text for each Blueprint graph).
2. The person makes the mod the Modkit's active mod (chosen at Modkit start), runs the setup
   script in the Output Log, pastes each graph (procedure in `tools/08`), compiles, saves.
3. The person says "done" for the whole batch. The agent reads the Modkit log (`tools/01`)
   and checks the saved assets once (not after every single paste).
4. The agent cooks, packs and installs (`tools/02`). The person enables the mod in the game's
   Mods menu (first time), starts the game and tests.
5. Results go into the mod's notes; the next batch bundles several fixes and tests.

## Working rules between person and agent

These came out of many weeks of work; they save more time than any tool.

- **The person's in-game test beats the agent's code reading.** When code and a test
  disagree, look for what the code reading missed, show the evidence, and ask for a retest
  (the person can be wrong too). Label findings "read from code, not tested in game" until
  they are tested.
- **Every test round costs a game start and a save load.** Bundle several features, tests and
  diagnostic log lines into each deploy; no separate probe builds.
- **Hand steps go into the chat as a numbered list**, never into the Modkit console: the
  Output Log floods with info lines and is close to unreadable for a person. Scripts log for
  the agent, with a unique prefix per mod (for example `MYMOD-OPS:`), and when the person
  must look at a log, give them the exact filter text.
- **Each command the person pastes (a `py "..."` line, a console command) gets its own code
  block**, so it can be copied in one click.
- **A string search in a saved `.uasset` shows names, not wiring.** Never conclude how a
  graph is wired from it. Read the graph through an export (`remote-execution/02`) or ask for
  a screenshot.
- **Keep notes per mod**: a plan (decisions, open points, what each build changed and how it
  was tested) and a list of API problems (what the game does not expose, the workaround).
  Tick an open point only with a record of what fixed it and where it was tested.
- **Keep a persistent memory of learnings** (whatever your agent supports). Most entries in
  `LEARNINGS.md` were found the hard way once and would have been found again without notes.
- **Comments inside Modkit assets stay neutral**: no names, no "our"/"my", no dates or plan
  references. Assets get handed out (see Publishing in `LEARNINGS.md`).
- **Co-op statements name the scenario**: mod installed only on the host, only on the
  client, or on both. Mod logic actors run on the host only.
- **Never change game assets by accident** (see `LEARNINGS.md`, "Modkit Python"), never
  delete assets from Python (crashes), and let the person delete assets by hand.
