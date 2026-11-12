## The mod does not show up or does nothing

- Check the branch. Only `releasebeta` loads mods (Steam, Properties, Betas).
- Check it is enabled: gear icon at the bottom left of the main menu, select Director, tick ENABLED, Apply, then restart the game.
- Read `Mods/mods.log` under `%USERPROFILE%\AppData\LocalLow\Gibbing Tree\Madness Project Nexus`. It says whether the game found and loaded `SwapUnaware`. With madnesswright cloned, `mpn.py log` reads it and Player.log for you.

## The INSERT menu is empty, only Close

Fixed in 0.17.1. It happened after the game unloaded and reloaded the mod, such as turning it off and on in the Mods menu. Update, or restart the game.

## I am stuck in a body I cannot move

Fixed in 0.10.2: a body any player controls is never frozen. On an older version press F2 to unfreeze, or F8 to go home.

## Teammates fight each other after a scene load

Fixed in 0.7.5. Playground spawns have no faction, and the game treats anyone outside your squad as a foe. Saving the scene again with 0.7.5 or later fixes old files. A grunt spawned in the Playground and never put in your squad can still turn on you: that is the game's rule.

## A scene load came up empty after F5

Seen in 0.10.0 with Keep my character and weapons ticked. Untick the box, or press F8 before loading.

## The load says the room is closed

Story levels lock rooms you leave. Pause, Restart the stage and load again.

## A turned zed came back bare

Only turns seen while 0.17.0 or later runs are remembered. Save the scene again after the turn.

## Does it work in the story?

Yes: story, arenas, custom stages and the Playground. Back up your saves first; see [Install and play](Install-and-Play).

## Which features have been played?

The change notes and the README say so per version. Many later features were built and deployed before any playtest; the README's Versions notes and [Versions](Versions) mark them. Report what you find in the [issues](https://github.com/m4bwav/mpn-director/issues) or the Workshop comments.
