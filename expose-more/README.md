# Expose more: use hidden game members in your Blueprint mod

The Bellwright Modkit only lets Blueprints use what the developers marked for Blueprints. Much more is there:
thousands of properties and functions that the game uses, but that the Blueprint editor refuses ("hidden"). For
example a village's production facilities, the settlement an NPC belongs to, or the data behind an open game
screen.

**Download: [expose-more.zip](https://github.com/haphi-b/bellwright-dev/releases/download/expose-more-2026-12-30/expose-more.zip)**
(release `expose-more-2026-12-30`, made from the public Modkit and game of 2026-12-17; newer ones appear under
[Releases](https://github.com/haphi-b/bellwright-dev/releases)). Unpacking it gives a folder `expose-more` with this
README and:

- **members.txt**: every class and struct of the game's code with all its members, and what a Blueprint can do
  with each one. Searchable with Ctrl+F, no AI needed. A guide on top explains how to read it.
- **expose_members.py**: changes the flags of the members you list in your Modkit's DLLs (the game's own code, and
  since 2026-12-30 also the engine's and its plugins'), so the Blueprint editor accepts them. Your cooked mod then runs in the normal game. **The game itself is never changed,
  and players of your mod need nothing.**
- **expose_targets.txt**: the list of members to expose. It holds an example (see the end of this page).

It needs Windows, the Bellwright Modkit and Python 3.8 or newer (no extra packages). An AI coding agent is not
needed: a free chat AI is enough to help you find your way, see below.

## How it works

Unreal keeps a small table for every member that it knows by reflection. One field of it says whether Blueprints
may read, write or call the member; the Modkit's editor checks that field, the game does not. The script finds
these tables in the DLL itself (no fixed offsets, no debug files needed, so it works on any Modkit build that has
the members) and changes only the fields of the members in your list. It checks every member against the
installed game first and writes nothing if one does not match, or if it cannot find the game (then pass `--game`,
see step 3). It keeps the original bytes, so `revert` brings
the DLL back exactly.

## Step by step

### 0. Python

If `python --version` in a terminal does not print a version, install Python from
[python.org](https://www.python.org/downloads/) and tick "Add python.exe to PATH" in the installer. If `python`
opens the Microsoft Store instead, use `py` in place of `python` in the commands below.

### 1. Find what you need

Open `members.txt` and read its guide (the top part). Then search, for example `=== UMistSettlement ` (with the
space) for a type. Each type's block lists:

- its members, each with its type and whether Blueprints can use it (`BP read`, `BP call`, ...) or not (`hidden`);
- for hidden members the exact line you need for `expose_targets.txt` (after `->`);
- **Held by** / **Returned by**: which members and functions lead to this type. Follow them backwards until you
  reach something your Blueprint already has (a screen widget, the player controller, an actor you found with
  Get All Actors Of Class, ...).

A member declared in a parent class is listed in the parent's block, and its target line uses the parent's name.

### 2. Let a free chat AI help (optional)

1. Attach the whole `members.txt` (about 4 MB) to a chat as a file. Current chats read such a file with their own
   tools.
2. Ask the chat to read the guide first (everything before the first `===` line) and to search the rest of the
   file instead of guessing.
3. Ask for a route, for example:

   > Read the guide at the top of members.txt, then search the file for what you need. I am in a Blueprint that
   > has the open caravan stop screen widget (UMistCaravanRouteStopEditWidget). Which members lead from there to
   > the village's production facilities? List the target lines for expose_targets.txt, copied exactly as they
   > appear after "->" in the file.

4. **Check the answer yourself in `members.txt`**: every member on the route must exist there, be `BP ...` or have a
   target line, and must not say `NOT IN GAME`. Chats invent member names; the file does not.

If a chat cannot take the file, paste the guide and the blocks of the types you are interested in instead, and
add the blocks of any type it names until the route is complete.

Only copy target lines into `expose_targets.txt`. Never run code that a chat writes against your Modkit DLL.

### 3. Expose the members

1. Open `expose_targets.txt` in a text editor. It already holds the four example lines: delete them unless you
   want them. Put your target lines in, one per line, and save it as UTF-8 (Notepad's default). `read` is safe;
   change it to `write` only if you really must set the value.
2. Structs: whenever a member you use is a member of a struct (`FMistBar.Member`) or has a struct type
   (`Struct<FMistBar>`), look up that struct's block. If it says `not BlueprintType`, add its
   `struct FMistBar blueprinttype` line too (it does no harm if not needed).
3. Members of the engine or a plugin go into the same list, with their module in front (see
   [below](#members-of-the-engine-or-a-plugin)).
4. Close the Modkit. Open a terminal (PowerShell or Command Prompt), go to the unpacked folder and check first:

   ```
   cd "<the folder you unpacked>\expose-more"
   python expose_members.py status
   ```

   Nothing is written. The output is fine when every member's line ends with `game: same` and the last line is
   `status only: nothing written`.
   - If your Modkit is not in `C:\Program Files\Epic Games\BellwrightModkit`, add
     `--modkit "<your Modkit folder>"` (no backslash right before the closing quote).
   - If your game is not in Steam's default folder, add `--game "<...\BellwrightGame-Win64-Shipping.exe>"`.
     If the game is not found, every line says `game: not checked` and `apply` refuses to write. `--no-game`
     writes anyway, without the check against the game (a member the game lacks then fails silently in the game).
5. If all lines are fine:

   ```
   python expose_members.py apply
   ```

   If it says it cannot write a DLL, close the Modkit and run the terminal as administrator. Either all DLLs of your
   list are written or none: it checks every line and every file first.
6. Start the Modkit. With "Context Sensitive" on, drag from a pin of the owner's type and search for the member.

The script keeps the original bytes in a file `<the DLL>.expose_members.json` next to each DLL it changes. Leave these
files there: `revert` needs them.

#### Members of the engine or a plugin

`members.txt` lists the game's own code. For a member of Unreal itself or one of its plugins, write the module in front
of the class, with a colon:

```
func Engine:APlayerController.ServerUpdateCamera call
```

- The module is the middle part of the DLL's name, `UnrealEditor-<Module>.dll`. Epic's C++ API reference names it on
  each class's page. The script finds the DLL in your Modkit by itself.
- Without a module the line is for the game's own code, so older lists work as they are.
- `status` tells whether the member is there and whether the game has it too. Editor-only modules are not in the game.

### 4. Build and share your mod

- Cook and upload your mod as usual. Players install it like any other mod.
- Keep `expose_targets.txt` with your mod's sources: the sources only compile in a Modkit patched with the same
  lines. Anyone who works on them needs the download and the same list.

### 5. After a game or Modkit update

- Run `status` again after every **game** update: a member the game no longer has fails silently in the game
  (it reads nothing or does nothing).
- A **Modkit** update or a Verify in the Epic launcher restores the original DLLs. Run `apply` again **before you
  open your mod's project**; don't save its Blueprints in an unpatched Modkit, where the exposed members fail to
  compile.

### Undo

```
python expose_members.py revert
```

puts the original DLLs back. A Verify of the Modkit in the Epic launcher does the same.

## Good to know

- Reading members is safe. Writing values or calling hidden functions can break the game state or a save: test in
  a throwaway save first.
- Functions marked `server RPC`, `client RPC` or `multicast RPC` in `members.txt` send network messages in co-op.
  Co-op behaviour of exposed members is untested in general.
- `editor-only` functions cannot be called even when exposed. `exec` functions are console commands.
- Event dispatchers need no patch: all of the game's are assignable already.
- Only members that Unreal knows by reflection (`UPROPERTY`, `UFUNCTION`) can be exposed. Plain C++ members, of the
  game or of the engine, cannot be reached at all.
- `members.txt` was made from the public Modkit and checked against the game build named at its top. After an
  update it may be out of date; `expose_members.py status` always checks your own Modkit and game.

## Example

The `expose_targets.txt` in the download shows a village's production facilities in the caravan stop screen:

```
prop UMistCaravanRouteStopEditWidget.Data                read public   # the open stop screen -> its stop
prop UMistCaravanRouteStopData.SupplyDemandTarget        read          # the stop -> the village's trading data
prop UMistSupplyDemandTradingData.ProductionFacilities   read          # the village's facilities
prop UMistTradingProductionFacility.FacilityName         read          # a facility's display name
```

Each facility in `ProductionFacilities` is one of the subclasses listed in the `UMistTradingProductionFacility`
block (crafting, harvesting, hunting, ...); cast it, and its outputs are readable in Blueprints already.
