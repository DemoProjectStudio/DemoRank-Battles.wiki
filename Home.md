# Introduction

**DemoRankBattles** is an exciting sidemod for **Forge** that expands the functionality of Pixelmon by allowing players to participate in competitive battles within configurable arenas. This system not only automatically assigns points to players based on their performance but also implements a ranking system that highlights the best combatants.

With this sidemod, administrators can create customized arenas, define specific rules for each battle (such as bans on certain Pokémon, moves, or items), and manage a ranking system that promotes balanced matchups between players of similar levels.

---

# Key Features

1. **Competitive Battles**:  
   Players can face off against each other in configurable arenas. Points are automatically assigned based on the outcome of each battle (win, loss, draw, or forfeit).

2. **Ranking System Based on Points**:  
   - **Available Ranks**: Bronze, Silver, Gold, Platinum, Diamond, and Challenger.  
   - You can only battle players who are one rank above or below your current rank, ensuring balanced matchups.  
   - Points are awarded or deducted based on player performance in each battle.

3. **Configurable Arenas**:  
   - Administrators can create multiple arenas with different configurations.  
   - Each arena can have multiple "rooms" to allow more simultaneous battles.  
   - Arenas can be ranked ("ranked") or unranked ("unranked").

4. **Customizable Rules**:  
   - Bans on specific Pokémon, moves, and items.  
   - Support for "tier" (allowed Pokémon) and "ban_tier" (banned Pokémon) systems.  
   - Rules can be configured for each battle via commands.

5. **Automatic Teleportation**:  
   - After a battle ends, players are automatically teleported back to their original location, optimizing the gameplay experience.

6. **User-Friendly Interface**:  
   - Interactive menu for players to select arenas and check room statuses.  
   - Clear notifications about battle progress and ranking changes.

7. **Custom Commands**:  
   - `/demoui open`: Opens the main battle menu.  
   - `/demoui createbattle`: Starts the creation of a new arena.  
   - `/demoui reload`: Reloads the plugin configuration.

---

# Example of Use

1. **Creating an Arena**:  
   An administrator uses the command `/demoui createbattle` to begin creating a new arena. They then define the arena's positions using `/demoui pos1` and `/demoui pos2`, and confirm the creation with `/demoui confirm ranked ArenaExample`.

2. **Starting a Battle**:  
   Two players enter a room using the interactive menu (`/demoui open`). Once both are ready, a countdown begins, and the battle starts.

3. **Assigning Points**:  
   - If Player 1 wins, they receive +30 points.  
   - If Player 2 loses, they lose -10 points.  
   - If the battle ends in a draw, both players receive +5 points.

4. **Reloading Configuration**:  
   If changes are made to the rules or arenas, administrators can reload the plugin configuration with `/demoui reload`.

---

# Available Commands

| Command                          | Description                                                                 |
|----------------------------------|-----------------------------------------------------------------------------|
| `/demoui open`                   | Opens the main battle menu.                                                 |
| `/demoui createbattle`           | Starts the creation of a new arena.                                         |
| `/demoui pos1`                   | Registers the first position of the arena.                                  |
| `/demoui pos2`                   | Registers the second position of the arena.                                 |
| `/demoui confirm <type> <name>`  | Confirms the creation of the arena (type: `ranked` or `unranked`).          |
| `/demoui reload`                 | Reloads the plugin configuration.                                           |

---