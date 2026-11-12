A scene is a snapshot of the room: who is where, facing which way, how hurt, how alert, frozen, guarding or patrolling, what each holds, the loose weapons, the bodies and the animations. Pause, press F11, type a name and press ENTER to save. Pause and press CAPS LOCK to list scenes; click one to load it.

Scenes are files under `%USERPROFILE%\AppData\LocalLow\Gibbing Tree\Madness Project Nexus\PlaygroundDirector\Scenes`, outside `Mods/`, because the game reads every `.json` in a mod folder as a MadCard. Scene files are at version 8 (0.17.0). Older files still load, without whatever their version did not save.

## What a load does

**Playground.** The load clears the room and spawns the saved characters, each in its saved room if that room is still there. You keep your body and place. A scene saved on another Playground stage loads that stage first.

**Story levels, arenas, custom stages, hubs.** You go back to the spot and room where you saved. After a moment for the room's own characters, the load puts the characters already there back the way they were, respawns the ones who died, and removes characters the scene does not hold. It never removes your squad, the playable characters, the level's scripted characters, bosses or cutscene actors. Bosses and cutscene actors are not saved at all.

## What is restored

- **Weapons and items** (0.7.0): each character's hands, holsters and grenade with the ammo left, plus every loose weapon in a room. In the Playground your own weapons are swapped back too. In a story or arena career your weapons belong to the career save, so only their ammo goes back. A weapon thrown or dropped since the save is picked back up, or replaced if it is gone. Quest items are never touched.
- **Bodies** (0.7.3): bodies of everyone who died after the save are cleared; older bodies stay.
- **Blood** (0.7.4): blood, bullet holes, casings and debris made since the save are removed. Blood is not painted back.
- **Teams** (0.7.5): a respawned character joins the squad its saved squadmates are in now, so teammates do not fight each other after a load.
- **Animations** (0.7.5, 0.17.0): the looping animation each unaware character was playing starts again half a second after the load. Since 0.17.0 a one-shot F4 animation is saved and played again too. Swings, reloads and dives from a fight are not replayed.
- **Infinite ammo** (0.11.0): each character gets the infinite ammo it had at save time.
- **Turned zeds** (0.17.0): a character a zed turned comes back as the same zed in the clothes it wore. Only turns seen while 0.17.0 or later runs are known; armor colours are the card's.
- **Other players** (0.8.0): see [Co-op](Co-op).

Boss bars are not saved. Doors, triggers and objectives are not rewound.

## Keep my character and weapons

A box at the top of the scene list (0.10.0). Ticked, a load leaves who you play and what you hold alone; players on pads keep theirs too. In a story level or arena you are still moved back to your saved spot. The box is remembered between games: `PlaygroundDirector/load-keeps-mine.txt` exists while it is ticked.

## Limits

- Story levels lock each room you leave. If the scene's room is closed, pause, Restart the stage and load again: from the start, the mod takes you straight to that room.
- A story, arena or custom scene saved on another stage shows that stage's name in brackets. Play that stage first, then load it.
- Arenas cannot be paused between waves. Save and load mid-wave or before the first wave.
- Every save and load writes a line to Player.log, and a story or arena load writes one line per saved character.
