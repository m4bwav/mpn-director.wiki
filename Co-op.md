## Two players (0.8.0)

The game has local co-op. Press **Start** on a pad to join and answer No to "Control Player One?" to keep the keyboard player as player one. **Start with both shoulder buttons** leaves. A joining player takes a free member of your squad; with none free, they join at the next door. In the Playground, put a squadmate in your squad first.

- The keyboard player drives Director: every key and mouse pick acts for player one. A pad player gets no Director buttons.
- No feature touches another player's character: F2 never freezes it, F9 lets go of a guard a player takes over, Clear corpses keeps a player's body.
- Scenes keep the other players' characters. A load puts a character a player plays now back on its spot with its saved weapons (only the ammo in a career) and nothing else.
- Player.log lines: `player 2 joined on pad 0`, `player 2 left`, `player 2 now plays <name> (<squad>)`.

## Arena co-op (0.9.0)

An arena career is built around one character, and a pad that presses Start in an arena waits for a squadmate a young career does not have. Director adds a **guest**:

1. Press Start on the pad and answer No to "Control Player One?".
2. A panel the pad drives lists the origins your career has unlocked, with their traits and bonuses. D-pad browses, **A** picks, **B** cancels.
3. The guest appears beside you at your level with the origin's armour and starter weapon.

- The guest is not part of your career: cash, XP, tokens, checkpoints and stats stay yours, and the guest is gone in the HQ.
- Player two's death never ends the wave; the guest is back once the wave is over. Your death still ends it.
- Only in arena stages. If you brought a hired squadmate, the game hands it to the pad and no panel shows.
- Each pad's last pick is kept in `PlaygroundDirector/arena-guests.txt` and offered first next time.

Arena co-op has not been played in a real session yet.
