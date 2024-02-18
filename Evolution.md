# Evolution of the approach
----
## Initializing the Agent - MCT Approach
----
Our project commenced with the implementation of a Monte Carlo Tree Search (MCTS) model. The initial phase involved formulating a node and state to encapsulate the Upper Confidence Bound for Trees (UCT). The Multi-Armed Bandit UCB1 algorithm was deployed to dictate the choice of the next node for simulation. To strike a balance between exploration and exploitation, we set an exploration constant of 1/√2. We introduced a discount factor of 0.9 for backpropagation of results.

Initial scoring functionality relied on the provided CalcScore method. However, the limited capabilities of this method became apparent due to the inherent intermediate rewards associated with sets and columns. 

### Demo

Random agent v Final MCTS agent

https://github.com/COMP90054-2023S1/assignment3-azul--agent-smith/assets/52160298/6f1120ee-8264-488c-a8db-718c5b1567c5

----
## Refining the Reward Function - MCT Approach
----
The next phase in developing the agent is to implement a custom reward function, introducing intermediate goals including accumulating four contiguous tiles in a row and forming sets.

Recognizing the penalty associated with unfinished rows at the conclusion of each round, we implemented weighting penalties, particularly emphasizing lines 4 and 5 where only 1-2 tiles were placed. Observations revealed that the center of the board accrued high scores as rounds progressed, prompting the implementation of a Gaussian 2D filter on the board. This modification served to incentivize the placement of tiles in the middle.

Given the inherent difficulty associated with completing the bottom tiles compared to their upper counterparts, we incorporated an additional bonus for the bottom tiles. Eventually, we replaced the Gaussian 2D filter with an enhanced weight increase for the middle three columns, recognizing the accumulation of points also on the top tiles.

The model was further improved by incorporating intermediary rewards for the bottom tiles, recognizing the benefits of placing 3 or 4 blocks on the final lines, even if incomplete. We also refined the move list during the expansion of the root node, thereby avoiding the initial movement of all tiles from the factory to the floor line. This modification was deemed necessary due to the negative scoring associated with the penalty for unfinished lines, compared to placing tiles on the floor where the player's score was guaranteed to remain at zero or above.

### Demo

Early MCTS agent v Final MCTS agent

https://github.com/COMP90054-2023S1/assignment3-azul--agent-smith/assets/52160298/660860d8-9425-4c52-a8da-a3360688fad7

----
## Competition with MiniMax - MCT Approach
----
The two runner up models we have decided to submit for this project was either the MCT or MiniMax model.The performance of our MCTS model against the MiniMax model was commendable, recording an average win rate of approximately 70% using a rudimentary heuristic. This is because of the custom reward function implemented in the previous phase by the MCT. They performed marginally better than a MiniMax agent with the basic CalScore heurisics. The team then decides to submit the MCT agent into the pre-competition under this basis of experimentation.

#### Preliminary competition results:  Position - 13/101 | Elo - +-13000

----
## Empirical Improvements - MCT Approach
----
### What didn't worked

When analyzing the MCTS performance and tree building method, it was noted that the MCTS tree was not effectively building up nodes at each round; it merely performed simulations on the initial set of children, gradually training them based on the final outcome. In response, tree expansions were implemented, where the algorithm would persist with the UCB1 node selection until it reached a node that had either not been fully expanded or not visited yet. Despite these enhancements, this approach demonstrated less consistency than the original single-node simulation method, resulting in an ELO reduction to approximately 11500.

This inconsistency was hypothesized to be a result of the UCT tree's excessive depth, which caused the root node backpropagation to train at a slower pace than required to select an appropriate move, even with a discount factor as high as 0.95. Consequently, we reverted to the original implementation of MCTS using single-layer node simulation training.

#### Preliminary competition results:  Position - 23/101 | Elo - 11500

### What worked

In the final stage of our model refinement, we increased the weight of the first move of the simulation from the root node, based on the number of lines placed. This adjustment ensured a greater emphasis was placed on the initial appropriate move compared to the random simulation scores. We also added a weighting mechanism favoring incomplete lines on the middle column tiles, further enhancing our approach to the game.

#### Preliminary competition results:  Position - 4/101 | Elo - 13350

An observation on the evolution of the MCTS algorithm is realising that Azul is a very round-by-round game, that greatly benefits maximising the 'reward' on each move especially during the early stages of the round. Deep planning stratergies led to worse performance possibly due to the large variance in each round, and assumptions that the enemy agent will perform the "best move" according to your algorithm to plan your move order is not the ideal strategy as there are various strategies that could be employed. This is why expanding only a single layer of nodes based on the root node had greater performance, and how adding a bonus based on the first move on the number of blocks are placed onto the lines led to a large improvement. 

An issue with the deep tree structure could also be due to each node alternating between the agent and the opponent, so the layer of node where the oponnent plays a move will still try to maximise the current player rewards, leading to the MAB selection performing exploitations of nodes that are bad moves from the oponnent instead of the best ones. To combat this the Q value of each node should be adapted such that it is calculated depending on which player the node corresponds to.

#### Preliminary competition results:  Position - 2/101 | Elo - 13508
![346168774_265078256055269_3892674511313685338_n](https://github.com/COMP90054-2023S1/assignment3-azul--agent-smith/assets/52160298/4827f66b-364b-4450-9982-db52e91df721)


### Demo

Deep Tree MCTS agent v Final MCTS agent

https://github.com/COMP90054-2023S1/assignment3-azul--agent-smith/assets/52160298/80b0f813-f4c4-4f38-b8aa-829fd61433d7