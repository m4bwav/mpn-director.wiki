Every key works in the story, arenas, custom stages and the Playground. Keys aimed at one character act on the character under the mouse. In co-op the keyboard player drives Director (see [Co-op](Co-op)).

| Key | What it does |
|---|---|
| INSERT | The Director menu. It pauses the game and lists every action as a button with its key, plus Clear corpses, Clear blood, bullet holes, casings and debris, Spawn a weapon and Build a wave, which have no key. An action aimed at one character asks you to click it after the menu closes; right click cancels. INSERT or ESC closes the menu. |
| F1 | Remove every living character except you, your F8 home body and the playable characters (player controlled, the career's core roster, or a Player-faction card such as Sanford, Deimos or Hank), the way the Playground's Clear All does. |
| F2 | Freeze everyone but you: AI, movement and animation. F2 again unfreezes the ones it froze. A frozen character stays frozen through F10 and still dies when shot. A body a player controls is never frozen. |
| F3 | Patrol squares. See [Patrols](#patrols). |
| F4 | A list of idle animations for the character under the mouse: its own idle emotes, then every looping clip in the game's library, with a filter box. Click one to play it; the character stops wandering while it poses. F4 or ESC closes. |
| F5 | Take control of the character nearest the mouse on screen, squadmate or enemy, in any room, through locked arena doors too. Your old body becomes an NPC. Works while you are dead. |
| F6 | Every other character goes back to unaware and forgets who it was fighting. They can notice you again. |
| F7 | Keep everyone unaware, re-applied twice a second, until you press F7 again. |
| F8 | Back to your own body, the one you had before the first F5. This happens by itself when the body you took dies, if your own body is alive. |
| F9 | The character under the mouse stands guard: it never moves, goes unaware, and fights anyone not on its team once it sees them. F9 again: back to normal. |
| F10 | The character under the mouse cycles: unaware to search, search to attack (you are its target), attack to unaware. |
| F11 | While paused: name the scene, ENTER saves it. See [Scenes](Scenes). |
| CAPS LOCK | While paused: the saved scene list, this stage's first. Click one to load it; ESC closes. |
| `\` (backslash) | Infinite ammo on the character under the mouse, you included. Again to take it away. See [Weapons and waves](Weapons-and-Waves). |
| `]` | The game's own boss health bar on the character under the mouse. Again to remove it. |
| `[` | Enemy becomes ally, ally becomes enemy. Players and your career's own characters are left alone. |

## Why these keys

The requester asked for F1 to F4 and F9 to F11 and to leave F5 to F8 and F12 alone. F12 is Steam's screenshot key. A decompile of the game found F1 to F4, F9 to F11, P and Delete read only by the developer console, the `-devtools` mod-test tools and the profile window's tab keys, and INSERT only by the `-devtools` tools. `\`, `]` and `[` are read nowhere. CAPS LOCK is the game's autowalk key; Director reads it only while paused, but the game may still toggle autowalk.

While a Director text box has the keyboard, keys that type (letters, `\`, `[`, `]`, U, P, Delete) and CAPS LOCK go to the box, not to Director. F keys and INSERT still work.

## Patrols

F3 shows a black square that follows the mouse.

- Left click drops it; U starts another.
- Click a square to select it (yellow outline). P turns it red (a stop) or black again; Delete removes it.
- F3 hides and shows the squares.

Squares belong to the body you control when you place them and show only while you control it. Whenever that body is an NPC, unaware, and not frozen or guarding, it walks the squares in a loop and halts at a red one. While a square is being placed or the mouse is on one, left click does not attack.

## Clear corpses and clear debris

Clear corpses removes dead bodies in every room of the level the way the game's developer console does. It keeps bodies a level may still need: your squad, the playable characters (a story squadmate can be revived), bosses, cutscene actors, the level's scripted characters, anything the game marks essential, and bodies dead under a second. Kill counts are not touched. Player.log gets a line: `cleared N corpses in room X and M in other rooms; kept K`.

Clear blood, bullet holes, casings and debris makes the same four calls as the Playground's Clear All.

## Filter boxes

Every list longer than 20 items has a filter box at the top: a weapon category, the throwables, the saved scenes and the Director menu itself. The enemy list and the F4 animations always have one. Matching ignores case and finds the text anywhere in the name. `*` stands for any run of letters and `?` for one, so `ak*7` finds AK-47. Saved waves show eight at a time, so their filter box appears from nine.
