## Spawn a weapon (0.11.0)

An INSERT menu entry. It pauses the game and stays open for more spawns.

- Categories are the game's own (Pistol, Revolver, SMG, Shotgun, Rifle, Heavy, Melee, Unarmed, Thrown, Shield, Wand) in the game's order; weapons with no category go in Other.
- Everything is listed, mods' weapons too, marked (mod). Weapons the Playground's spawn menu leaves out are marked `*`.
- **Props** (0.16.0): 28 held props the game keeps but lists nowhere, such as the clipboard, the crates, laptop, keyboard, umbrella, rock, bottle and cake. They are not added to random loot, the market or arena drops.
- A click puts the weapon in your hands (a grenade goes to the grenade slot; what you held drops). Tick **Drop it on the floor in front of me** to spawn it there instead.
- Broken cards (no model, or a preset with no base gun) are left out, and Player.log names them. A weapon that still fails is marked (failed) for the session.

### Search (0.15.0)

A SEARCH button on every weapon picker opens one search window over every weapon or throwable, with its kind, category and, where the card gives it, damage and magazine size. ENTER picks the top match; ESC goes back. A Recent row keeps your last five picks for the session.

## Infinite ammo (0.11.0)

Point at any living character, you included, and press `\` (backslash). It is the game's own InfiniteAmmo trait: magazines still empty and reloads still play, but spare magazines, grenades and other thrown weapons never run out. Melee weapons still wear out. Green flash on, white flash off. It stays with the body through F5 and F8 and ends when the body dies. Scenes remember it.

## Boss bar (0.12.0)

`]` gives the character under the mouse the game's own boss health bar, the one story and arena bosses use. The game shows one boss bar at a time; an older one comes back when someone hits that character. A dead character's bar goes two seconds after death. Your HUD health bar stays.

## Team change (0.12.0)

`[` turns an enemy into an ally or an ally into an enemy, as seen by the keyboard player. An ally joins a squad on your side and drops its target. An enemy goes back to the squad it came from, or joins one shared Director enemy squad, and starts fighting. Players and your career's own characters keep their team.

## Build a wave (0.12.0 to 0.14.0)

An INSERT menu entry. **Add an enemy** lists every enabled character card. Each row has:

- a weapon button: **Own weapons**, or any weapon from the Spawn a weapon list;
- **Dual wielding: off/on** (0.14.0); when on, an **Off hand** picker. The game decides whether the character can hold the pair. A refused pair is carried as a backup the enemy switches to;
- **Throwable** (0.13.0): any grenade-slot throwable. The enemy throws it on its own when fighting, and gets the card's own stack;
- **Infinite ammo / Normal ammo**, **Boss bar**, **Copy** and **Remove**.

**Max enemies alive at once** (0.14.0, default no limit) caps how many of the wave are alive together. Each death brings in the next one in list order until the list is used up.

**SPAWN the wave** spawns them the way the Playground's Spawn Units does: one new squad that fights you and everyone else, at the room's entrances (near you when the room has none), already fighting.

Type a name and **Save the wave** to keep it. Waves are files at `PlaygroundDirector/Waves/<name>.txt`, one enemy per line, at file version 3. Older wave files still load.
