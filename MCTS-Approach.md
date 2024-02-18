Modified Monte Carlo Tree Search AI:

# Table of Contents
- [Governing Strategy Tree](#governing-strategy-tree)
  * [Motivation](#motivation)
  * [Application](#application)
  * [Solved challenges](#solved-challenges)
  * [Trade-offs](#trade-offs)     
     - [Advantages](#advantages)
     - [Disadvantages](#disadvantages)
  * [Future improvements](#future-improvements)

## Governing Strategy Tree  

![Monte-Carlo-tree-search-algorithm](https://github.com/COMP90054-2023S1/assignment3-azul--agent-smith/assets/52160298/dd3f73bb-f486-43d6-882d-c07918caed7d)

### Motivation  
Our motivation for this particular approach was to create an AI agent that can effectively play and compete in Azul by maximising the points the agent can incur with each move taken. MCTs prove to be an excellent choice to simulate and evaluate potential game scenarios. It also thrives in board games such as Azul that have strategic depth and a variety of differing outcomes.

[Back to top](#table-of-contents)

### Application  
Our MCT AI agent navigates the game by using MCTs to make decisions at every turn of the game. It simulates possible moves from the board state and evaluates the outcomes of taking that move using a custom-made reward function. The tree policy or simulation policy was determined by the 'pruneMoves' function which selected a subset of all possible moves to investigate further in the MCTS. 

### Pruning  
In order to develop a tree that performs simulations on reasonable moves to be evaluated in each step, the MCTs are pruned with 'pruneMoves'. This reduces the computational load by only further developing moves or nodes that meet certain criteria and removes the issue on the first round where there is no penalty for placing lines on the floor tile as the score cannot go below 0. The pruning methodology was discovered empirically, as the first round of the game had a move list length greater than 40, so all moves that placed a majority of lines into the floor are not considered. Similar pruning ideas were implemented for different move sizes, such as placing all the tiles onto the floor when there are more than 20 moves available, and placing 3 or more lines onto the floor when there are more than 5 moves available.

### Scoring
The main component of this method is the use of a customer scoring/reward function and tree policy (simulation policy). The agent runs simulations on the expanded states until there are no tiles remaining, then calculates the difference in score between the player and opponent board states as the Q value used to determine the Upper Confidence Bounds (UCB1) node.

![image](https://github.com/COMP90054-2023S1/assignment3-azul--agent-smith/assets/52160298/8f0e4f61-c32c-4577-972a-40dfebb34c2a)

The reward function consisted of several adjusted components based on Azul's bonus scoring:

1. Row Bonus: A reward is given if an entire row on the player's board is filled.
2. Set Bonus: A bonus is granted for completing sets of specific tiles.
3. Unfinished Penalty: This penalty is applied for any unfinished lines or rows if they aren't completing a column or a set, and an additional penalty for 1-2 placed on the last 2 lines.
4. Lines Bonus: Rewards based on the number of completed lines on the player's board.
5. Tiles Bonus: Bonus points for placing tiles on the board, especially in early rounds.
6. Start Bonus: Extra points are awarded if the player is going to start the next round.
7.) Move Bonus: Extra points based on the number of blocks placed onto the lines on the first move of the simulation.

This reward function is designed so that the MCT will be pushed to make decisions that not only benefit simple gains but emphasize the creation of patterns in the board that the agent can benefit from at the end of the game with bonus points, and creating structures early on the board that leads to larger accumulation of points in later rounds such as central columns. The game of Azul is a complex game that needs more planning than just enforcing the rules of the game while playing. The final outcome of the game is also highly dependent on the extra bonuses the player can gain at the very end. Incorporating these bonuses in the custom reward (scoring) function considers this particular game mechanic and trains the agent to exploit it too.


[Back to top](#table-of-contents)

### Solved Challenges
The MCTS approach provided solutions to several challenges in designing an AI player for Azul:

1. Dealing with Complexity: The complexity of the game posed a significant challenge. Given the number of possible moves, the tree of game states expands rapidly, leading to a large search space. The use of MCTS limited to a single depth with a custom reward function and pruning strategy helped manage this complexity. MCTS, by its nature, uses random simulations to estimate the value of each move, avoiding creating deep trees that become unrepresentative of the game state.

2. Defining Reward Function: Creating an appropriate reward function was a critical challenge. The function needed to capture the game's nuances and reward strategic moves that may not immediately result in points but are likely to in future turns. The team addressed this by creating a dynamic reward function, incorporating different aspects of the game state, such as row completion, set bonuses, penalties for unfinished lines, and bonus points for starting.

3. Managing Computational Resources: Running simulations for MCTS can be computationally heavy, especially if the game's state space is large. The team addressed this by introducing a pruning strategy, effectively reducing the number of actions to consider in each state. This approach helped balance the exploration-exploitation trade-off without requiring excessive computational resources. Aside from that, the MCT itself has a self-imposed time limit of 0.95 seconds due to the 1-second limitation that acts as the maximum computational run time for each move. The move with the best score explored by the MCT as the time runs out will be used as a playing move by the agent.

4. Adapting to Game Progression: The game of Azul involves changing dynamics as the game progresses, making it necessary to adjust the AI's strategy accordingly. This challenge was solved by incorporating bonuses and penalties that are dynamically adjusted based on the stage of the game (early vs. late game), allowing the AI to adapt its strategy according to the game state. In early games (the first 2 rounds) bonuses were added in getting centre control of the board state for the accumulation of points in the future. Pushing the MCT agent to explore decisions to develop a solid row or column pattern earlier on in the game.

[Back to top](#table-of-contents)


### Trade-offs  

The use of MCTS has trade-offs. It requires significant computation time and resources to run, especially for a game like Azul with a large decision space. Additionally, the quality of the AI's decisions heavily relies on the design of the reward function.

#### *Advantages*  

1. Tuning Rewards: The MCTS approach in this project allows for fine-grained tuning of the reward function, allowing the AI to incorporate complex strategies, including long-term planning.

2. Dealing with Large Search Spaces: One of the main reasons why this method was considered is because of its ability to handle games with large state and action spaces like Azul. With the given constraints, it is able to adapt to the ever-changing game state and adjusts the player's strategy based on the repeated simulations undertaken at every turn of the game, using a large emphasis on the first move played.


#### *Disadvantages*

1. Computational Resources: MCTs are computationally expensive to run. Running a large number of simulations for every single turn will require significant computing power and time. Hence the self-imposed time limit was passed on to the agent. In more complex game scenarios, the agent may not be able to fully simulate the nodes a sufficient number of times, potentially reducing efficacy in long-running simulations due to the increased variance. This was in part remedied by adding a bonus on the first move played and limiting the depth of the nodes to a single layer.

2. Performance of Reward Function: The performance of an MCT agent is highly dependent on the quality of the reward function. If the reward function fails to represent strategic values or fails at capturing the game's subtle mechanics, the MCT agent may perform poorly.

[Back to top](#table-of-contents)

### Future improvements  
Future improvements to the MCTS-based AI player for Azul could include optimizations to the reward function to better balance short-term and long-term.

[Back to top](#table-of-contents)