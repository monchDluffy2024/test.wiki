# Heuristic Function Explanation

This heuristic function evaluates the current state of the **Azul** game and returns a numerical score indicating the desirability of the game state for the agent. It is designed to assess the game's complex decision-making elements such as player and opponent scores, tile placements, and potential future bonuses. The goal is to create a well-rounded evaluation that balances immediate scoring with future strategic opportunities.


#### 1. **Round Number Calculation (`round_num`)**

```python
round_num = (4 - len(game_state.bag) // 20)
```

- **Purpose**: The game of Azul has 5 rounds, and this calculation estimates the current round based on the remaining number of tiles in the bag. As the bag becomes emptier, the game progresses towards the final rounds. The `round_num` influences how future bonuses are weighted, with later rounds giving less weight to long-term bonuses.

---

#### 2. **Game State Deep Copy (`game_state_eval`)**

```python
game_state_eval = copy.deepcopy(game_state)
```

- **Purpose**: This creates a deep copy of the current game state to perform calculations and state modifications, such as simulating the end of the round, without affecting the actual game state. This ensures that the evaluation can simulate future states without altering the live game.

---

#### 3. **Player and Opponent State Extraction**

```python
plr_state = game_state_eval.agents[self.id]
enemy_state = game_state_eval.agents[self.id * -1 + 1]
```

- **Purpose**: Retrieves the game state for both the agent (player) and the opponent. These states include information like their score, grid state, and the number of tiles collected.

---

#### 4. **Simulating the End of the Round**

```python
game_state_eval.ExecuteEndOfRound()
```

- **Purpose**: Simulates what happens at the end of the current round, including updating the player’s grid and calculating scores. This allows the heuristic to account for the impact of the current round’s tile placements on the player's and opponent's future score potential.

---

#### 5. **Grid Tile Count Differences (`get_grid_tileCnt`)**

```python
grid_tile_cnt_diff, tile_exist_diff = self.get_grid_tileCnt(game_state_eval)
```

- **Purpose**: This function compares the number of tiles on both players' grids and evaluates how many types of tiles exist in each player’s grid. These metrics are useful for estimating the strategic advantage a player may have in terms of completed rows, columns, or sets of tiles.
    - **Grid Tile Count Difference**: This evaluates the difference in the number of placed tiles on the grids, which directly impacts scoring opportunities.
    - **Tile Existence Difference**: This measures how diverse each player's grid is in terms of tile types, which can be crucial for scoring bonuses.

---

#### 6. **Player and Opponent Score Calculation**

```python
player_score = plr_state.score
enemy_score = enemy_state.score
```

- **Purpose**: Directly extracts the current score for both the player and the opponent. This serves as a foundation for the heuristic's evaluation since scoring is a key objective of the game.

---

#### 7. **Bonus Estimation (`get_estimated_bonus`)**

```python
player_bonus = self.get_estimated_bonus(game_state_eval, plr_state, round_num)
opponent_bonus = self.get_estimated_bonus(game_state_eval, enemy_state, round_num)
```

- **Purpose**: This function estimates the potential bonus points that each player can earn, which are based on completing rows, columns, or sets of tiles on their grid. These bonuses represent future scoring opportunities, which are particularly important in the later stages of the game.
    - **Row, Column, and Set Bonuses**: The function calculates bonuses for completing rows, columns, or all five tiles of the same type (set) using a separate helper function. These bonuses are adjusted based on the current round to account for diminishing returns as the game progresses.

---

#### 8. **Final Evaluation Score**

```python
return (player_score - enemy_score) + player_bonus - opponent_bonus + grid_tile_cnt_diff - tile_exist_diff
```

- **Purpose**: The final score is a weighted sum of several factors:
    - **Current Score Difference**: The difference between the player’s and the opponent’s current score.
    - **Bonus Difference**: The difference in potential future bonuses.
    - **Grid Tile Count Difference**: The number of tiles each player has placed on their grid.
    - **Tile Existence Difference**: How diverse the tile placements are on each player's grid.

---

### Supporting Functions

#### `get_grid_tileCnt(game_state)`

This function compares the number of tiles on both players' grids and counts how many types of tiles have been placed. It returns two differences:

- **Grid Tile Count Difference**: The difference in the number of placed tiles on each player’s grid.
- **Tile Existence Difference**: The difference in the variety of tiles placed, which can affect potential future bonuses.

---

#### `get_estimated_bonus(game_state, player_state, round_num)`

This function estimates the bonus points the player could potentially earn for completing rows, columns, or sets of tiles. It calculates these bonuses by assessing the player’s current grid and estimating how many tiles are needed to complete these units. The function adjusts the bonus points based on the current round to account for diminishing returns as the game progresses.

---

#### `get_bonus(bonus_unit, game_state, player_state, round_num, flag)`

- **Purpose**: This function calculates the potential bonus points for completing a specific unit (row, column, or set). It checks whether it is feasible to complete the unit based on the number of vacant spots and the availability of corresponding tiles in the game’s bag. The estimated bonus is then scaled by the round number.

---

#### `get_tile_indices(flag, player_state, i, j)`

- **Purpose**: Determines the specific tile indices on the grid for rows, columns, or sets depending on the evaluation type (row, column, or set). This helps determine if a tile has been placed or if a vacancy exists.

---

#### `is_bonus_feasible(vacant_unit, bag_dic)`

- **Purpose**: Checks whether the bonus can be realistically achieved by evaluating if the vacant units on the player’s grid can be filled with the available tiles in the bag. This prevents overestimating bonus points when the required tiles are no longer available.
