# Computational Approach

In this project, the Minimax algorithm was applied to build a competitive Azul game agent. The algorithm was integrated into the agent to evaluate all possible moves in the game tree and select the one that minimizes potential losses while maximizing gains. The Minimax approach was critical in simulating opponents’ moves and ensuring the agent makes optimal decisions against any strategy.

The implementation uses dynamic search depth control based on the number of available actions. This allowed us to mitigate high computation costs when the action space is large. By pruning non-optimal moves, Alpha-Beta reduced unnecessary calculations, enhancing performance.


### Strengths: 
Minimax provided a structured approach for decision-making, simulating both the player and the opponent, and helped the agent identify strong moves by evaluating future game states.
### Limitations: 
The complexity of Azul’s game space means that a full-depth search is computationally expensive, leading to slower decision-making during play. We mitigated this by limiting the search depth and introducing a heuristic for early cutoff.

# Motivation

The main motivation for this project was to design an **intelligent Azul agent** that could challenge human players by making well-thought-out moves. The challenge in Azul lies in balancing immediate rewards and future gains, so the use of **Minimax with Alpha-Beta pruning** was ideal for maximizing rewards.


#  Application

In practice, the Minimax algorithm was used to calculate the optimal move for the agent by evaluating all possible future game states up to a certain depth. The game state includes the player’s tile patterns, wall progress, and the availability of tiles in the center. The agent simulates both the player’s and the opponent’s moves to determine the best strategy for scoring and disrupting the opponent’s plans.

- **Search Depth**: A practical search depth was selected based on performance constraints.
- **Evaluation Function**: A custom evaluation function was used to assess the utility of a game state, factoring in tile placement, synergy in completing rows or columns, and potential penalties.
- **Action Execution**: Based on the evaluation, the agent performs actions like taking tiles and placing them on the board.
- **Game Tree Exploration**: The agent constructs a game tree, simulating future game states based on possible moves from both itself and the opponent(s).
- **Alpha-Beta Pruning**: During the search, it prunes branches of the game tree that are deemed suboptimal, speeding up decision-making.


# Solved Challenges

One of the main challenges was dealing with Azul’s vast game state space, which made a full-depth search impractical. To overcome this, we used depth-limited Minimax and a heuristic evaluation to approximate the quality of game states without searching to the end of the game. Another challenge was designing an evaluation function that properly reflected the complexity of Azul’s scoring system, including penalties and rewards for various moves.

- **Game Complexity**: Azul has a dynamic action space that changes each turn, making it harder to predict long-term outcomes. This was tackled by dynamically adjusting the search depth.
- **Computational Efficiency**: Simulating potential game states for each possible move is computationally expensive. We solved this by implementing Alpha-Beta pruning, which cut down on unnecessary evaluations.
- **State Evaluation Heuristics**: Designing a reliable heuristic to evaluate partially completed player boards was tricky, as it required balancing immediate score with future potential. We fine-tuned the heuristic to account for both **tile placement strategy** and **penalty minimization**.

# Trade-offs
### Advantages
- **Optimal Decision-Making**: The Minimax algorithm, enhanced by Alpha-Beta pruning, ensured the agent made the most effective decisions by evaluating the consequences of moves over several turns.
- **Adaptability**: The agent dynamically adjusts its depth of search depending on the complexity of the game state, leading to better time management.
- **Performance Gains with Alpha-Beta Pruning**: This allowed for significantly faster decision times without sacrificing the quality of the decisions.

### Disadvantages
- **Heuristic Sensitivity**: The quality of the Minimax decision heavily relies on the quality of the heuristic. A poorly tuned heuristic could lead to suboptimal gameplay.
- **Depth Limitation**: To avoid exceeding time limits, we had to limit the search depth in scenarios with large action spaces, which might cause the agent to miss out on deeper strategic opportunities.

# Future Improvements

Looking ahead, there are several potential improvements:

- **Improved Heuristics**: Further refinement of the heuristic evaluation could help the agent better handle edge cases, like when the penalty for overdraw becomes a critical factor late in the game.

- **Parallel Processing**: Leveraging multi-threaded or **parallel processing** could enhance the agent’s efficiency, allowing it to explore deeper branches of the game tree within the same time frame.
- **Dynamically Adjust Threshold**:  Instead of using a hardcoded value, adjust the threshold dynamically based on the total number of available actions. The more actions available, the higher the threshold. Or adjust the threshold based on the stage of the game. In the early phase, exploring more actions might be important, while in the later phases, focusing on fewer but more critical actions may be more beneficial.

- **Combining with Other Algorithms**: we could explore hybrid algorithms, such as combining Minimax with Reinforcement Learning.
