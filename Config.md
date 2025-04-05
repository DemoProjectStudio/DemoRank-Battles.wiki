### FILES

## Config

`config\DemoBattleApi\config.json`

```json
{
  "ranks": {
    "Bronze": 1000,   // Points required to exceed the rank
    "Silver": 1500,
    "Gold": 2000,
    "Platinum": 2500,
    "Challenger": 4000,
    "Diamond": 3000
  },
  "winPoints": 30,  // Points awarded to the winner
  "lossPoints": 10  // Points deducted for the loser
}
```

## Player Data

`config\DemoBattleApi\playerdata.json`

```json
[
  {
    "player": "DemoProject",
    "rank": "Bronze",
    "points": 61
  }
]

```
## Arenas

`config\demoui\arenas\example_arena.json`

```json
{
  "name": "Name of the json",  // do not modify
  "displayName": "<editable>",
  "type": "ranked",
  "rooms": [
    {
      "pos1": {
        "x": 5,
        "y": 94,
        "z": -10
      },
      "pos2": {
        "x": 3,
        "y": 94,
        "z": -4
      },
      "playersInRoom": []
    }
  ],
  "clauses": {
	  "ban_pokemon": "MissingNo", <--- Maintain at least one data in any arena, whether ranked or unranked.
	  "ban_item": "",
	  "ban_move": "",
	  "ban_tier": "",
	  "tier": ""
  }
}
```

## Lang

`config\demoui\lang\en_us.json`

```json
{
  "menu_title": "Battle Menu",
  "menu_unranked": "Unranked",
  "menu_ranked": "Ranked",
  "menu_unranked_lore": [
    "Play without ranking",
    "Enjoy casual battles!"
  ],
  "menu_ranked_lore": [
    "Compete in ranked battles",
    "Show your skills!"
  ],
  "unranked_menu_title": "Unranked Mode",
  "ranked_menu_title": "Ranked Mode",
  "player_joined_room": "[DemoUI] %s has joined the room.",
  "player_not_in_arena": "[DemoUI] You are not in any arena.",
  "battle_start_countdown": "[DemoUI] THE BATTLE STARTS IN %d.",
  "room_no_players": "[ROOM] NO PLAYERS",
  "room_one_player": "[ROOM] %s \u003cNO OPPONENT\u003e",
  "room_full": "[ROOM] FULL ROOM (%s vs %s)",
  "return_previous_location_failed": "[DemoUI] Failed to return to your previous location. Dimension not found.",
  "return_previous_location_success": "[DemoUI] You have been returned to your previous location.",
  "return_previous_location_error": "[DemoUI] An error occurred while returning to your previous location.",
  "no_previous_location_found": "[DemoUI] No previous location found. You have left the arena.",
  "error_player_already_in_room": "Player is already in the room.",
  "error_player_not_in_server_world": "Player is not in a ServerWorld!",
  "player_teleported_to_available_room": "[DemoUI] You have been teleported to an available room.",
  "all_rooms_full": "[DemoUI] All rooms are full. Please try again later."
}

```