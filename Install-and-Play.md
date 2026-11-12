## Before you start

Back up your saves before you use Director in a story career. Scene loads move characters, swap weapons and remove characters (a removal counts as a kill for the level). The madnesswright toolkit's `mpn.py backup` makes a copy; copying the `Madness Project Nexus` folder under `%USERPROFILE%\AppData\LocalLow\Gibbing Tree` by hand does the same.

## Switch to the releasebeta branch

The normal release build of the game does not load mods. In Steam, right-click MADNESS: Project Nexus, choose Properties, then Betas, pick `releasebeta` and let it update.

## Install from the Workshop

1. Open the [Director Workshop page](https://steamcommunity.com/sharedfiles/filedetails/?id=3822329165) and click Subscribe.
2. Launch the game.
3. Click the gear icon at the bottom left of the main menu.
4. Select Director, tick ENABLED, click Apply and restart the game.

## Install from a zip

A zip made by `pack.ps1` (see [Build from source](Build-from-Source)) holds a `SwapUnaware` folder and `install.cmd`.

1. Unzip it anywhere on the computer that plays.
2. Double-click `install.cmd`. It copies `SwapUnaware` into `%USERPROFILE%\AppData\LocalLow\Gibbing Tree\Madness Project Nexus\Mods`, replacing an older copy.
3. Enable it from the gear icon as above. The list shows it as Director; `install.cmd` still prints the old name, Swap And Unaware.

Copying the `SwapUnaware` folder (`info.txt` and `Managed/SwapUnaware.dll`) into that Mods folder by hand does the same.

The folder, DLL and Harmony ID are still `SwapUnaware`, so an enabled copy stays enabled across the renames.

## First steps in game

- Press INSERT for the Director menu. It pauses the game and lists every action as a button with its key.
- Press F5 with the mouse near any character to play as it; F8 takes you home.
- Pause, press F11 to name and save a scene; CAPS LOCK while paused lists your scenes.

The full list is on [Keys and features](Keys-and-Features).
