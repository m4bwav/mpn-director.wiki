## What you need

- Windows with the .NET SDK and PowerShell 7.
- MADNESS: Project Nexus installed on the `releasebeta` branch. The build compiles against the game's own `Managed` DLLs (net48, `Private=false`); nothing from the game is copied into the repository or the zip.
- Python and a clone of [madnesswright](https://github.com/m4bwav/madnesswright) next to this repository, for `mpn.py`. `pack.ps1` uses it to find the game unless you point it elsewhere.

## Build

```sh
pwsh ./pack.ps1 -Version 0.17.1
```

This builds `src/SwapUnaware.csproj` to `build/`, stages the mod folder at `dist/stage/SwapUnaware` and writes `dist/SwapUnaware-<version>.zip` holding the folder, `install.cmd` and the README.

The game's `Managed` folder is found in this order: the `-GameManaged` argument, the `MPN_MANAGED` environment variable, then `mpn.py where`. Set `MPN_PY` when `mpn.py` is not at `../madnesswright/skills/madnesswright/scripts/mpn.py`.

## Deploy and read the logs

```sh
python -I ../madnesswright/skills/madnesswright/scripts/mpn.py deploy dist/stage/SwapUnaware --force
python -I ../madnesswright/skills/madnesswright/scripts/mpn.py log
```

`log` reads the game's `Mods/mods.log` and Player.log after you play.

## Regression checks

```sh
dotnet run --project tests/DirectorFreezeChecks/DirectorFreezeChecks.csproj
```

The checks use game stubs, so they need no game. They cover freezing on both swap paths, infinite ammo bookkeeping, the weapon list's grouping, the boss bar, saved waves, team change, the list filter and weapon search, and scene memory. CI runs them on every push and pull request. Run them before every commit. A pass does not replace a playtest.

## Code layout

- `ModEntry.cs` adds one component per feature to a host object. `Feature.cs` is the base class: it skips while paused, logs exceptions, and switches only itself off after five in a row.
- `Director.cs` holds the INSERT menu. Each feature adds its own entries in `Register()`.
- `LossSwapPatch.cs` and `AttackBlockPatch.cs` are the two Harmony prefixes.
- `SceneData.cs`, `SceneFeature.cs`, `SceneItems.cs`, `SceneMemory.cs`, `SceneMess.cs` are the scenes.
- `Game.cs` has the shared helpers: the pick under the mouse, the playable check, claim release.

Game members were checked against beta v2.20.a (build 25615196). Check them again in a fresh decompile after a game update. Never commit game DLLs or decompiled code.

## Releasing a version

Bump the default `-Version` in `pack.ps1`, update the description in `mod/info.txt` when the keys or features changed, add `change-notes-<version>.txt`, and tag `vX.Y.Z`. Then see [Workshop updates](Workshop-Updates).
