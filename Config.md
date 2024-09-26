| **Configuration**                  | **Details**                    | **Description**                                             | 
|------------------------------------|--------------------------------|-------------------------------------------------------------| 
| **Description**                    |                                | Configuration settings for the DemoRankBattles plugin, defining rankings, points system, seasons, and season rewards for players.                    | 
| **rankings**                       |                                | Edit the point thresholds that players must reach to achieve each rank.    | 
| `challenging`                      | 4000                           | Points needed for the Challenging rank.                              | 
| **points**                         |                                | Points awarded to players for winning or losing battles.                    | 
| `win_points`                       | 30                             | Points given to a player for winning a battle.                         | 
| `lose_points`                      | -20                            | Points deducted from a player for losing a battle.                    | 
| **seasons**                        |                                | Settings related to the periodic reset of player points and rankings.      | 
| `enable`                           | true                           | Activates the seasonal reset feature.                                | 
| `season_length_days`              | 30                             | Duration of each season in days.                                      | 
| `broadcast_new_season`            | true                           | Broadcasts a message to all players when a new season starts.       | 
| `notify_players`                   | true                           | Notifies players individually about the start of a new season.      | 
| `points_reset_to`                  | 0                              | Points to reset player scores to at the start of a new season.         | 
| **season_rewards**                 |                                | Settings for distributing rewards to top-performing players each season.   | 
| `enabled`                          | true                           | Enables the season rewards feature.                                  | 
| `top_rewards`                      |                                | Rewards for the top players at the end of the season.                     | 
| `Top1`                             | - give <player> minecraft:diamond_sword 1 | Reward for the top player.     | 
