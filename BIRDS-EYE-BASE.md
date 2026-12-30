# Bird's Eye Base: a free camera from above for your own mod

With Bird's Eye Base the player leaves the character standing and looks at the land from above. The camera, its keys, the bar with the key hints and the loading of the land
below it are done. Your mod only says when the view starts and ends, and adds whatever you want to do in it.

- Pure Blueprint: no native access, no changed game files.
- You copy it into your mod. Your players don't need a second download, and a new version of the Base can't break your mod.
- It has no start key of its own. The [example](#2-example-one-key-starts-and-ends-the-view) below adds one.

**What the player can do in the view**

| Keys | What they do |
|---|---|
| The game's movement keys (WASD), or hold the left mouse button and drag the land | move |
| The game's sprint key | move faster |
| Mouse wheel | height |
| Right mouse button, or Ctrl + left mouse button | turn and tilt |
| H | hide the key bar, and show it again |

## 1. Copy the Base into your mod

1. Open your mod in the Modkit.
2. Open the **Mod Manager** (its icon is in the toolbar) and go to the page **Uploading**. Under **Mod Dependencies**, enter the Workshop ID `3866647562` and press **Add**.
   The files then lie in `/Game/Mods/BirdsEyeBase/`, a yellow folder in the Content Browser; your own mod's folder is red.
3. In the Content Browser, make a folder `Base` in your mod and **move** all files from `BirdsEyeBase` into it: `/Game/Mods/<YourMod>/Base/`. Move them inside the editor, not in the
   Windows Explorer, or they lose the links between each other.
4. Back under **Mod Dependencies**, pick `3866647562` in the list and press **Remove**. The files stay: they are part of your mod now.

**Don't skip steps 3 and 4.** A mod that only refers to the Base doesn't contain it: without the Base installed, the view does nothing.

**Add** also subscribes you to the Base on Steam. You don't need that: unsubscribe on its Workshop page, or the game loads the Base as a mod of its own, too.

Keep the folder as it is: don't rename anything in it, and put your own things outside of it. That is what makes [updating](#5-take-over-a-newer-version) easy.

## 2. Example: one key starts and ends the view

This is all a mod needs. It takes three assets of your own, outside the folder `Base`.

**The key**
1. Create an **Input Action** `IA_<YourMod>_View`, value type Digital (bool). In its **Player Mappable Key Settings** set the `Name` to something no other mod uses, for example
   `<YourMod>_View`. Two mods with the same name would share one key setting.
2. Create an **Input Mapping Context** `IMC_<YourMod>` and map your action to a key. Pick one the game doesn't use.

**The Blueprint**

3. Create a Blueprint with the parent class **Mist Mod Logic Actor**. The game starts it by itself after a savegame has loaded.
4. In **Begin Play**, connect one after the other:
   - `Delay`, 2 seconds
   - `Enable Input`, with `Get Player Controller`
   - `Add Mapping Context` (from `Enhanced Input Local Player Subsystem`) with your context, priority 0
   - `Register Input Mapping Context` (from the same subsystem's `Get User Settings`) with your context, so that players can change the key
5. Add the event of your input action. From **Started**:

```
Started
  -> Get Actor Of Class (BP_BirdsEyeView, the one in your own folder Base)
  -> Branch: Is Valid?
       True -> Branch: Is View Running?
                 True  -> End View
                 False -> Set End Key Action (your input action)
                          -> Start View
```

`End Key Action` is only for the key bar: it then shows your key with the word "Back".

A key is just one way. A button, an item or a quest can call `Start View` as well. The game's screens have to be closed for it, so close your own window first if it is one of them.

## 3. Calls and events

They all belong to `BP_BirdsEyeView`. Get it with `Get Actor Of Class`. In the Blueprint menu you find the calls under **Bird's Eye**.

| Call | What it does |
|---|---|
| `StartView` → Started | Starts the view. **Started** is false when it could not: the view is running already, a game screen is open, the character is not alive, or another mod's bird's eye view has the picture. |
| `EndView` | Ends it: picture, keys, mouse and HUD as before. Does nothing when the view is not running. |
| `IsViewRunning` → Running | Is the view running right now? |
| `GetLandUnderMouse` → Found, Point | The point of the land or water under the mouse. Trees, rocks and buildings in front of it are ignored. **Found** is false at the sky and where the land is not loaded. |
| `GetOpenScreen` → Screen | The game screen in front, or none. The view goes on behind most screens: ask this before your own keys or widgets do something. |

| Event | When |
|---|---|
| `OnViewStarted` | The view has just started. |
| `OnViewEnded` | The view has just ended, no matter why. The picture may still be on its way back. |

**Follow the events, not your own key.** The view can end without you: when the character is hurt or dies, or when the game takes the picture. So bind your own event to each of them once
(`Bind Event to On View Started`, `Bind Event to On View Ended`), after the delay in Begin Play. Show your things in the first one and clean up in the second.

## 4. Settings

Variables of `BP_BirdsEyeView`, category **Bird's Eye Settings**. Set them from your own Blueprint before `Start View`, not in the Base itself: a newer version would undo that.

| Setting | Default | What it is |
|---|---|---|
| `ShowKeyBar` | on | The bar with the keys at the bottom. Off: none, for example for one of your own. |
| `HideGameHud` | on | Hides the game's HUD during the view, except the parts for raised squads. |
| `BringLandToForeground` | on | See below. |
| `EndKeyAction` | none | Your input action that ends the view, for the key bar. |
| `StartDistance` | 3000 | Distance from the camera to the point it looks at when the view starts, in cm. |
| `MinDistance` | 500 | The nearest the mouse wheel gets, in cm. |
| `MaxDistance` | 60000 | The farthest the mouse wheel gets, in cm. |
| `ZoomStep` | 0.82 | One step of the wheel multiplies the distance by this. Between 0 and 1; nearer to 1 is finer. |
| `StartTilt` | 60 | How far the camera looks down at the start, in degrees. 0 is level, 90 straight down. |
| `MinTilt` | 20 | The flattest look, in degrees. |
| `MaxTilt` | 89 | The steepest look, in degrees. Stay below 90. |
| `MoveSpeed` | 0.7 | Speed of the movement keys, in camera distances per second: the higher the camera, the faster. |
| `FastFactor` | 2 | How much faster with the sprint key. |
| `TurnSpeed` | 0.4 | Degrees per unit of mouse movement, on top of the player's own mouse sensitivity. |

**`BringLandToForeground`:** the game only calculates what happens far away from the character. With this on, about 200 x 200 m around the middle of the picture are played for real: the player
sees real people there, but fights and spawns also happen for real, and it costs performance. Turn it off if your mod only needs the look from above.

## 5. Take over a newer version

Your graphs find the Base by folder and name. If the new files end up in the same place, all links stay.

1. Back up your mod's folder, `Game\Saved\Mods\<YourMod>` in the Modkit. Then close the Modkit.
2. In the Windows Explorer, delete the folder `Game\Saved\Mods\<YourMod>\Assets\Mods\<YourMod>\Base`.
3. Open the Modkit with your mod. **Don't open or save your own Blueprints yet**: the Base they link to is not there right now. If the Modkit offers to re-open assets, answer No.
4. Do steps 2 to 4 of [Copy the Base into your mod](#1-copy-the-base-into-your-mod) again, with the same folder `Base`.
5. Open your Blueprints and compile them.

**Never delete the folder `Base` inside the editor.** That would remove the links from your graphs.

**What stays the same in every version:** the name `BP_BirdsEyeView` and all calls, events and settings in this guide. New ones can be added. Everything else in the Base can change, also the
events you see on its graph pages. So use only what is listed here.

## 6. Good to know

- **Several mods with the Base** work side by side, each with its own copy. Only one view runs at a time: the second `Start View` answers with Started = false.
- **The character stays where they are** and the game goes on. They can be attacked, and the view then ends.
- **Open screens:** the view and its keys go on behind most of the game's screens, only the key bar is gone meanwhile. Behind the ESC menu, the map and a conversation the keys pause. Behind the building menu, and while the
  player commands a squad, only the movement keys and Ctrl + left mouse button belong to the view, all others to the game.
- **The Base is only the view.** The character's own keys, such as F, are off during it, and a building can only be placed near the character, not at the mouse.
- **Your own keys in the view** work as in the example. Don't use the keys of the view (first table) for something else.
- **Co-op is not tested**, neither with the mod only on the host, nor only on a client, nor on both.

**Something doesn't work?** The Base writes to the game's log. Open `%LOCALAPPDATA%\Bellwright\Saved\Logs\Bellwright.log` and search for `BE:`. "ready" means the Base has started, and there is a
line for every start and every end. When `Start View` answers false, the log says so too, except when your own view is simply running already.
