# 02 Cook, pack, install

## Goal

Build one mod headless in about a minute and install it into the game, instead of the Mod
Manager's Cook and Package (which first cooks the whole game: one to two hours, and it ran
out of memory twice). Optionally only fill the Modkit's `Saved\Mods\<Folder>\Pak` for an
upload from the Mod Manager.

## Needs

PowerShell (Git Bash rewrites the `/Game/...` arguments), the Modkit, the game. The mod must be
the Modkit's **active** mod and all its assets saved. The Modkit may stay open.

## Method

Let `K` = Modkit folder, `F` = the mod's folder name.

1. **Package list.** Read `K\Game\Saved\Mods\F\modinfo.json`; take every key of
   `assetsToCook` that starts with `/Game/Mods/F/`. Print the list first: an empty list means
   a wrong Modkit, wrong folder or an inactive mod. Stop then.
2. **Cook** (all packages in one list, `+`-separated; each command below is one command line,
   wrapped here for reading):

   ```text
   K\Engine\Binaries\Win64\UnrealEditor-Cmd.exe "K\Game\Bellwright.uproject" -run=Cook
     -TargetPlatform=Windows -Compressed -iterate -IterativeIgnoreIni -TargetConfig=Shipping
     -cooksinglepackagenorefs "-PACKAGE=/Game/Mods/F/A+/Game/Mods/F/B" -unattended
   ```

   Redirect its output to a file and show the lines matching `Packages Cooked|Success -|Error:`.
3. **Pack lists.** The pack reads two files in `K\Game\Utils\`. Back both up, write yours,
   and restore the originals afterwards in a `finally`:
   - `Response.txt`: one line per package:
     `"K/Game/Saved/Cooked/Bellwright/Content/Mods/F/<Name>.uasset" "../../../Bellwright/Content/Mods/F/<Name>.uasset"`
     (forward slashes, LF line ends, a final newline).
   - `CommandsList.txt`: one line:
     `-Output="K/Game/Saved/Mods/F/Pak/F" -ContainerName="F" -ResponseFile="K/Game/Utils/Response.txt"`
4. **Pack:**

   ```text
   K\Engine\Binaries\Win64\UnrealPak.exe "K\Game\Bellwright.uproject"
     -CreateGlobalContainer="K\Game\Saved\Mods\F\Pak\F_global"
     -ProjectStore="K\Game\Saved\Cooked\Windows\ue.projectstore"
     -CookedDirectory="K\Game\Saved\Cooked" -Commands="K\Game\Utils\CommandsList.txt"
     -log -compressed -v -CryptoKeys="K\Game\Utils\Crypto.json" -encryptindex -sign
     -patchpaddingalign=2048 -platform=Windows -multiprocess -nopak
   ```

   Show the line `Input: N Packages`; N must equal the number of `Response.txt` lines.
   (The full command line the Mod Manager itself uses is in
   `K\Engine\Programs\UnrealPak\Saved\Logs`.)
5. **Install** into `<Game>\Content\Mods\F\`: `F.utoc`, `F.ucas` from the Pak folder, `F.pak`
   and `F.sig`, and modinfo.json. The `.pak`/`.sig` pair is a 381-byte empty pak with an
   encrypted index, made by the Mod Manager's second UnrealPak call
   (`UnrealPak "K\Game\Bellwright.uproject" "K\Game\Saved\Mods\F\Pak\F.pak" -ProjectStore=...
   -CookedDirectory=... -log -compressed -cryptokeys=... -encryptindex -sign
   -patchpaddingalign=2048 -platform=Windows -multiprocess`, log line "Created empty pak
   file"). Once it exists it can be reused; a mod that was never cooked by the Mod Manager can
   use a copy of another mod's pair.
6. **Installed modinfo.json:** copy it from `K\Game\Saved\Mods\F\`. Entries for
   `/Game/Mist/...` in `assetsToCook` / `modifiedAssets` and the `assetHashes` come from game
   assets opened while the mod was active; if the mod deliberately overrides no game asset,
   drop them in the installed copy. If it does override one, keep them.
7. The person enables the mod in the game's Mods menu once; the game needs a restart to load
   a changed mod.

## Pitfalls

- **Cook all the mod's packages every time.** Cooking only the changed ones leaves only those
  in the project store; the pack then holds just them (`Input: 2 Packages`, a smaller
  `.ucas`) and the mod loses its other assets in game.
- A new asset must be in modinfo's `assetsToCook` (the Modkit adds it when the asset is
  saved) or it is never cooked.
- The pack writes `F_global.*` intermediates next to the output; the next pack overwrites
  them. Leave them.
- Swapping the active mod drops the other mods' cooked packages: cook while the mod is
  active.
- With two Modkit installs, make the Modkit folder a parameter (environment variable) and
  print it: a cook in the wrong Modkit rewrites that Modkit's cooked metadata.
- Unsaved assets are cooked in their saved state. If Save All refuses to save after a fix,
  deploy anyway: the cook loads the saved package and compiles it again.
- After an upload from the Mod Manager, redeploy so the installed modinfo.json matches the
  Modkit (otherwise the local install shows the old title/version).

## Done when

- The printed package list equals the mod's assets, the cook ends with `Success`, and
  `Input: N Packages` equals that count.
- After a game restart the mod shows in the Mods menu with its modinfo title, and a
  PrintString line from its logic actor appears in the game log.
- Changing one asset and redeploying keeps all other assets working in game.
