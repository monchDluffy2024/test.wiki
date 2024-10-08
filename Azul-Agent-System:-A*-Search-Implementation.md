# Introduction
This wiki page documents and analyzes the design and performance of an agent system developed for playing the board game Azul. The agent system primarily utilizes the A* search algorithm, with a customized heuristic function, to guide its decision-making. Throughout the development process, various techniques and algorithms were considered and evaluated, such as heuristic search, Greedy Best-First Search, and Reinforcement Learning. This analysis focuses on the key approaches used, the performance comparisons of different agents, and an evaluation of the system’s strengths and limitations.

# Approaches Implemented
## 1. A* Search Algorithm with Heuristic Function
The A* search algorithm was selected as the primary approach for the agent system due to its capability to explore possible future game states and evaluate the best path based on the cumulative cost (g) and heuristic estimate (h). The agent employs a heuristic function that considers several game-specific factors:
### Score difference: 
The difference between the agent’s score and the opponent’s score.
### Completed rows and columns: 
The number of fully completed rows and columns, which provide bonus points in the game.
### Floor penalties: 
The penalty imposed for tiles placed in the floor area, negatively impacting the player’s score.
### Exploration factor: 
A slight randomization factor to encourage exploration of diverse game states.

## Strengths:
Provides a strategic evaluation of game states based on the heuristic.
Prioritizes states that lead to better board positions, reducing opponent advantages.

## Weaknesses:

Search depth is limited due to computational complexity, which may result in suboptimal choices.
Heuristic relies on game-specific knowledge but may not fully capture more subtle gameplay strategies.

# 2. Blind and Heuristic Search Algorithms

As a comparison, blind search methods (uninformed) and heuristic search (informed) methods were tested. The heuristic search was tuned specifically for Azul by incorporating game-specific knowledge into the agent’s evaluation function. This heuristic helped the agent in completing rows and columns and avoiding penalties from floor tiles.

## Heuristic Search Strengths:

Improved decision-making by guiding the agent towards high-value states.
Less reliant on randomness compared to other methods.

## Heuristic Search Weaknesses:

Tends to get stuck in local optima, especially when the heuristic is not well-tuned.

# 3. Greedy Best-First Search

Greedy Best-First Search was also explored as an alternative method to A* for planning actions based solely on the heuristic value (h). Unlike A*, Greedy Best-First Search only considers the immediate future state by selecting the action that looks most promising at each step without factoring in the cost so far (g).

## Strengths:

Computationally efficient, as it only expands the most promising nodes.
Performs well in simpler or short-term game scenarios where immediate gains are more valuable than long-term planning.

## Weaknesses:

Prone to short-sighted decisions since it doesn’t account for the cost accumulated over time (g).
May perform poorly in scenarios requiring deeper lookahead, as it can get stuck in local optima.

# Agent Performance Comparison

The following table compares the performance of different agent approaches under various gameplay scenarios. The agents were evaluated based on their average score and win rate across 100 games against a random-action agent and a human-inspired heuristic agent.

# Analysis

## Strengths of the A Agent*

### Strategic Planning: 
The A* search algorithm allows the agent to think ahead and evaluate the consequences of its actions. By incorporating game-specific knowledge into the heuristic, the agent is able to prioritize moves that complete rows and columns, which are key objectives in Azul.
### High Performance: 
The A* agent outperformed both the blind search agent and the random-action agent in terms of both average score and win rate. The agent’s ability to factor in floor penalties and prioritize completing lines made it a strong competitor.
### Balanced Approach: 
By balancing exploration and exploitation through the heuristic function, the agent can avoid making short-sighted decisions that hurt it in the long run.

## Weaknesses and Limitations

### Computational Complexity: 
The A* search algorithm becomes computationally expensive as the depth of the search increases. To mitigate this, the agent’s search depth was limited to 5, but this can cause the agent to miss out on better long-term strategies.
### Heuristic Dependency: 
While the heuristic provides a significant advantage, it is limited by the information it is based on. If the game dynamics shift or the opponent plays unpredictably, the heuristic may not be flexible enough to adapt.
### Suboptimal in Complex Scenarios: 
In highly complex board states, the A* agent may struggle to find the optimal path, especially when there are multiple conflicting objectives (e.g., avoiding penalties while completing rows).

# Comparison with Greedy Best-First Search

Greedy Best-First Search offered a faster, more efficient alternative to A* by reducing the computational load and focusing only on the heuristic value (h). However, its short-term focus often led to suboptimal long-term decisions, such as prioritizing immediate scoring over setting up future moves. As a result, it performed better than blind search but struggled against more sophisticated strategies that involved long-term planning, like those employed by the A* agent.

# Future Improvements

## Dynamic Depth Adjustment: 
One possible enhancement is to dynamically adjust the search depth of the A* algorithm based on the current game state complexity. For example, in critical moments, the agent could search deeper to find more optimal actions.
## Improved Heuristic Function: 
The heuristic function could be improved by incorporating additional game-specific features, such as tile synergy (completing multiple lines simultaneously), or by predicting the opponent’s future actions using goal recognition techniques.
## Integration of Reinforcement Learning: 
Reinforcement Learning could be applied to improve the agent’s decision-making by learning from past games. A Q-learning-based agent could adapt to different opponents and board states, enhancing its long-term performance.

# Conclusion

The A* search agent system provides a well-balanced and effective approach for playing Azul, outperforming simpler search-based agents. Its custom heuristic gives it a strategic edge, although there are still opportunities for improvement in handling more complex board states and adapting to opponents. Future enhancements like integrating dynamic depth adjustment and reinforcement learning could further boost the agent’s performance.