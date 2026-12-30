# Bird's Eye: the game members it needs

Bird's Eye is a mod on top of [Bird's Eye Base](../BIRDS-EYE-BASE.md). Its source comes with the mod: **Import Mod From Workshop** in the Modkit opens it.

**You only need this page to change or copy one of the parts below in the Modkit.** Players need nothing, and neither do the Base and the part `StartKey`.

These parts use members of the game that the Modkit hides. Without them exposed, the Modkit does not compile the parts' Blueprints. To expose them:

1. Get [expose-more](../expose-more/README.md) (the version of 2026-12-30 or newer: one line is for the engine).
2. Put the lines below into its `expose_targets.txt`. For a single part, its block is enough; `MoveOrTearDown` also needs the four lines of `UseAtMouse` for
   `ServerStartInteractionInternal` and `FMistInteractableObject`.
3. Close the Modkit, run `status`, then `apply`, as its guide says.

```
# ---- UseAtMouse: F at the mouse ------------------------------------------------------------------------------------------
# A villager's page, without the 5 m check of the game's own way
func AMistOasisPlayerController.ClientSetInspectedNpc                  call
# The game closes that page again in the next frame when the villager is over 5 m from the character: only while this is set, so it is emptied after opening
prop AMistOasisPlayerController.InspectedNpc                           write
# A building's page or a gate: the last step of the game's own F, for an object of our choice (MoveOrTearDown uses these four too)
func UMistInteractorComponent.ServerStartInteractionInternal           call public
struct FMistInteractableObject                                         blueprinttype
prop FMistInteractableObject.Target                                    write
prop FMistInteractableObject.Provider                                  write
# What an unfinished building will be: the game lets only some kinds be managed before they are built
prop UMistTownConstructionSiteStructureData.CompleteStructureData      read
# A storage's window alone, without the character going into an interaction with it
func AMistOasisPlayerController.ClientOpenInteractableInventory        call
# A storage opens only within this distance of the character: raised for the moment of opening, then put back
prop UMistContainerComponent.MaxOpenDistance                           write

# ---- MoveOrTearDown: relocate and deconstruct at the mouse (with the four of UseAtMouse above) -----------------------------
# Which action: 1 relocate, 2 deconstruct, 4 remove a plan (the building component's own numbers)
prop FMistInteractableObject.CustomId                                  write
# A piece of road or wall goes by its number
prop FMistInteractableObject.InstanceId                                write
# Relocate and deconstruct run for a second; letting go of F ends it
func UMistInteractorComponent.ServerStopInteraction                    call public
# In that second the character must stay within this distance; below zero the game does not check it. Set while the building menu's modify mode is on
prop UMistBuildingComponent.InteractableProperties                     write public
prop FMistInteractableProperties.InteractDistance                      write
# What a building allows, for the prompt
prop UMistBuildingTemplate.bCanDisassemble                             read
prop UMistBuildingTemplate.bCanStillRelocate                           read

# ---- AimAtMouse: building and commanding a squad with the mouse --------------------------------------------------------------
# Writes the view the game aims a building along; the camera manager overwrites it with the real one in the same frame
func Engine:APlayerController.ServerUpdateCamera                       call
# "You are too far away to place the item there": more than twice this from the character. Raised while placing, then put back
prop UMistBuildingComponent.PlaceableTemplate                          read
prop UMistPlaceableTemplate.MaxDistance                                write
# E: the game's command mode; everything in it then runs through the game's own keys. The squad: is there one to command
func UMistPlayerCommandComponent.Command_Enter                         call
prop UMistPlayerCommandComponent.CommandedCombatGroup                  read
```
