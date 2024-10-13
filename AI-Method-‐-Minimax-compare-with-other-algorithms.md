# Overview

This document provides a critical analysis of the different algorithms implemented for the Azul game agent in our system. The focus is on comparing three key approaches: Minimax, A Search*, and Greedy Algorithm. We explore the strengths and weaknesses of each, evaluate their performances in various game scenarios, and highlight the improvements made during development.

# Implemented Approaches

## Minimax Algorithm

Minimax is a decision-making algorithm commonly used in two-player, turn-based games. It simulates all possible moves for both players and assumes that both play optimally. The algorithm selects the move that maximizes the agent’s score while minimizing the opponent’s potential gains.

#### Key Characteristics:

- Explores the entire game tree to a specified depth.
- Utilizes a heuristic evaluation function to estimate the value of terminal and intermediate game states.
- The implementation includes pruning techniques (like alpha-beta pruning) to reduce computational load.

#### Strengths:
- Optimal Decision-Making: The Minimax algorithm, enhanced by Alpha-Beta pruning, ensured the agent made the most effective decisions by evaluating the consequences of moves over several turns.
- Adaptability: The agent dynamically adjusts its depth of search depending on the complexity of the game state, leading to better time management.
- Performance Gains with Alpha-Beta Pruning: This allowed for significantly faster decision times without sacrificing the quality of the decisions.

#### Weaknesses:

- Heuristic Sensitivity: The quality of the Minimax decision heavily relies on the quality of the heuristic. A poorly tuned heuristic could lead to suboptimal gameplay.
- Depth Limitation: To avoid exceeding time limits, we had to limit the search depth in scenarios with large action spaces, which might cause the agent to miss out on deeper strategic opportunities.

## A Search Algorithm*

A* is a pathfinding and graph traversal algorithm that uses a heuristic to estimate the cost from the current state to the goal state. In Azul, A* evaluates game states based on a combination of past moves (actual cost) and estimated remaining moves (heuristic cost).

#### Key Characteristics:

- Combines depth-first search with a heuristic to evaluate potential states.
- Prioritizes expanding nodes (game states) with the lowest cost, effectively balancing exploration and exploitation.

#### Strengths:

- Efficient when an accurate heuristic is designed, which can speed up the search for optimal moves.
- Works well for games where future outcomes are uncertain and need to be estimated based on current board states.
- Suitable for shorter search depths with large game states due to its focus on optimizing move selection.

#### Weaknesses:

- Requires a well-tuned heuristic function to perform effectively.
- May struggle with deeper game trees if the heuristic is not accurate enough to guide the search efficiently.

## Greedy Algorithm

The greedy algorithm is a simpler approach that always selects the move with the immediate highest gain based on the current state of the board. It does not consider future moves or the opponent’s strategy.

#### Key Characteristics:

- Chooses the best immediate action without looking ahead to future states.
- Easy to implement and computationally fast.

#### Strengths:

- Extremely fast in decision-making due to limited depth and simple evaluations.
- Suitable for scenarios where quick responses are needed without extensive calculation.

#### Weaknesses:

- Often leads to suboptimal long-term strategies as it ignores future consequences of current actions.
- Vulnerable to more sophisticated agents that consider both short-term and long-term outcomes.

# Performance Comparison
## Performance Comparison

| Algorithm         | Average Win Rate vs Random (%)  | Strengths                                         | Weaknesses                                        |
|-------------------|----------------------|--------------------------------------------------|--------------------------------------------------|
| Minimax           | 95                   | Strong long-term planning | Computationally expensive, heuristic sensitive   |
| A* Search         | 65                   | Efficient pathfinding, heuristic-driven          | Limited foresight, depends heavily on heuristic  |
| Greedy            | 60                   | Fast decision-making, low computational cost     | Short-sighted, fails to anticipate opponent moves |
| Random      | 50                   | Simple                              | Ineffective, lacks strategy                      |
