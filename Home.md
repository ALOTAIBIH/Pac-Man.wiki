# **COMP90054 - Pac-Man Capture The Flag**
#### **Team Name** : pac-pac-pac

### **Abstract**
	
For the Pac-Man competition, it was implemented distinct strategies for both offensive and defensive agents because they work individually based on the game state and circumstances they are working upon. In this wiki will describe the strategies and algorithms that used in designing the agent such as Monte Carlo Tree Search, (A*) Heuristic Search Algorithms. Besides tweaking the algorithm based on the game state, it was also applied some techniques to maximize the score while defending our areas of the food.
	
### **Introduction**

The Pac-Man game is a competition between the Red team and Blue team. Each team comprised of two agents -ghost for defensive and Pacman for attacking. The goal is to eat all the dots while avoiding the ghosts. In the beginning, we are observing and understanding the game environment and deciding what kind of agent might act. We examined the game by operating the baseline team and noted that establishing a set of features might be valuable in implementing a Mento-Carlo agent. We created different plans for both defensive and offensive agent because their actions on environments were different.

### **Techniques Used**
		
1. [Heuristic Search](Heuristic Agent)
2. [Monte Carlo Tree Search](Monte Carlo Agent)

### Challenges 

1. Locating the defensive agent to maximize the possibility of eliminating the opponent Pacman.

2. When the ghost is nearby, prioritizing the plan on how to eat the capsule 


3. Recognizing the suitable features and corresponding weights in Monto-Carlo.

4. Monitoring all the potential places of the next best move for our Pac-Man, if the opponent ghost is near in those places to evade getting killed. 

5. stuck the agent in the centre of the map and he is not able to restart the attack
	
### Strategies Which Worked
	
[Link to Strategies Page](https://github.com/COMP90054-classroom/contest-pac-pac-pac/wiki/Design-Choices)
1. Locating the ghost near the middle of the network improved in the quick discovery of the opponent Pacman.
2-Designing the Pacman move to either back home using A* to avoid getting killed or consume capsule if capsule available and it is not in the ghost way.
3. Tracing the location of the opponent based on the area of the food eaten.
4. Forcing our Pacman to back home and save food after calculating a percentage of total food available once it goes for the hunt. 
5. Dividing the main problem into sub-problems and using many plans to prioritize our strategy.

### **Evaluation Metric and Critical Analysis**	
	
[Link to Evaluation and Critical Analysis Page]
	
we assessed our agents versus baseline agents. Each other doing various random maps and examined their achievement to assist us to determine which one is doing great when presented to an unseen network.

### **Future Work**
		
1. using Game Theory to predict the opponent's moves.
2. Using the Q-learning algorithm due to ability navigate the map more efficiently, eating food is crucial to winning the game.
3. Making behaviour of our agents more autonomous.
	
### **Team Members**

1. Ankita Dhar – 1154197
2. Zexi Liu - 813212
3. Hissah Alotaibi- 1042537
	
### **Conclusion** 
	
In the beginning, we began by generating different strategy for both offensive and defensive agents. However, after rigorous analysis from running the replays, we recognised that it does not act appropriately. Therefore, we improved these strategies for our agents. We were dividing the problem into subproblems assisted us in planning better strategies to let agents more reliable in random layouts.  

***

## **Strategies Used**
---

### **Offensive Agent Strategies**
---

* ***Inferring from the game environment***


In the beginning, we ran the baseline team, noticing how the agents are working and then we were designed our algorithms and features that will be utilised. First, it was implemented an essential strategy of arriving the opponent's map and eat the nearest food using A* and maze distance as a heuristic. Next, we implemented back home function, for our Pacman, to return home after some eating food to save that food and maximise the possibility of winning. We also used a strategy for avoiding ghosts by calculating all the routes available from the current game state to back home. 

* ***Implement Monte Carlo Tree Search with features and weights***

The algorithm that tried was Monte Carlo Tree Search linked with features and weights. The weights recorded manually to examine how they work versus staff teams and refresh accordingly. The result of this method was that the Pacman was wasting many movements, whereas moving to the opponent's maze and turning home. it was good in consuming food but did not escape properly while the ghost agent is chasing.

* ***Connection Monte Carlo with Heuristic Techniques***

After that, it was implemented A* for accessing the opponent's team and backing home after consuming food. This method assisted us to avoid many moves that Monte Carlo singly was losing. Because of A* measures the nearest path to reach home. The aim was to touch the home edge for store food.

* ***Improving returning home***

The Monte-Carlo approach was losing a lot of moves for turning home. So, we decided the use of the service of A* in calculating and finding the shortest distance to return home for avoiding ghosts. This strategy also served in protecting our Pacman from accessing the dead ends.
![taking_best_action_returning_home](uploads/6b639324a6205cef1b6351762db1a331/taking_best_action_returning_home.mp4)

* ***Applining Scared Timer Strategy***

To obtain the advantage of the capsule, we checked if the enemy ghost is scared. If our Pacman successful eating the capsule and the ghost is scared, he will ignore its presence and continue consuming food in the deepest trapped that agent can not able to access easily to it when the agent was not scared. After agent return as a normal ghost, our Pacman tries to back home safely to store food. This method provided massive achievement assistance, and help us to win consistently facing staff basic and medium teams. The next aim included enhancing the features, weights to improve the performance.
![offensive_scaredtimer_strategy]()

* ***identify the position of the ghost before attacking***

After examining the replays of performance of our team versus the other teams, our attacking Pacman when he returns the home identifies the enemy Pacman that attempts to kill it first before backing as an attacking agent.

-----
### **Defensive Agent Strategies**
-----

****Ghost has two modes (behaviours)****
1. Patrolling - when invader’s location is not in defender’s Sight Range
2. Chasing  -  when the invader is in defender’s Sight Range
------

1.  ****Patrolling Mode:****

* **inference and tracking Invader locations**

In the beginning, we used the k-mean food clustering to infer invader’s locations. This idea is based on the assumption that the invaders will go to the next closest food after successfully ate food while the defender was not around. The algorithm goes as follows, if there’s food missing, then we fit 2-centroids K-mean model and use a search algorithm to one of the centroids that are closest to the missing food.
However, we decided not to use K-mean algorithms because it could not scale well and exceed planning time for the larger amount of food and larger map size in Pre-competitions.

For the later stage of development, we made use of the noise observation and perform Bayesian Inference on invader’s locations.

* **When opponent Pacman eats our food Tracking it**

Considering the defensive agent was just capable of direct recognizing only when it is five maze distance away. To enhance the tracking strategy, the food list we are defending was considered to check which food was lost to roughly locate the opponent when we are running to kill it. ![ghost_chasing_enemypacman]()

* **Finding the best defending position for our ghost**

During our attempted to select the right position for our ghost, firstly, we located our ghost to the closest food position from the entry point, so it was successful in starting stage. However, after seeing the replays versus the staff teams, we understood that our ghost was not able to defend the food at the border. Finally, we located the ghost in central the map. This had a critical benefit of observed the opponent Pacman while it attempted to enter our home map. After killing the opponent Pacman, it returns to the centre location.
![initial_ghost_position]()

2.  ****Chasing Mode:****

* **When the scared timer is on, avoid or suicide**

Suicide: the timer is 40 moves for the defender, sometimes it is better to suicide than keep distance to the invader. The trade-off is that defender could exit scare mode earlier and start chasing invader again. This highly depends on the distance from the current invader’s position to the respawn position. If the respawn position is very close to the invader’s position and the timer still remains large, then the defender will decide to suicide. On the other hand, if the invader is way distinct from respawning and our defender will end scare mode in 2 moves, in this case, avoiding invader is definitely a better move

* **Avoid: letting the ghost two moves away and never goes into trap**

The strategy we also attempted was to let the ghost two steps away when the ghost is scared to avoid getting consumed by the Pacman agent. This tactic was not always useful. However, in some cases when the opponent Pacman attack is not robust, the defensive ghost attempted to hinder the Pacman by moving two steps away, to letting it not escape and when the scared time was off, ghost kills it.







***

### **Technique Used**
---
* A* Heuristic Search

---

### **Motivation**
---

It used A* for searching the nearest food in the list of foods and selecting the action that decreases the distance to that food. The problem faced was not dodging the ghosts of the enemy team, so it kept taking the same path.

A*  was used as it is beneficial in finding a path around the barriers efficiently. It is also flexible to combine heuristic information such as calculated distance to the nearest food and capsule.

A* has also beneficial in balancing between the current cost and the expected cost of arriving the goal. It examined the path that has the cheapest sum in each step.

---
### **Methodology**
---
In A* the agent's current position and a goal position (changes as per the requirement) was given. The plan is using an optimal path to arrive in the goal area while dodging ghosts. The heuristic function considers as one of the most important features of A* which provides an estimation distance to the goal. 'getMazeDistance' method already implemented that uses two positions as input to give the number of moves required to access from one place to other avoiding walls.

A* algorithm fundamentally takes all legal action that can take from the current location. It uses that action on Pacman to reach the next area and estimates the cost to take that action and estimated cost to the goal. The cost was 1 for all step in our scenario, which remains continuing as the path grows while getMazeDistance gives the distance to the goal, as described above.  In the next iteration, A* will investigate the shortest path from the lowest sum of the cost of the way taken plus estimated cost to the goal.

A* was utilised in different scenarios. For example, A* used for finding a path to attack position, finding the way return home when chasing by the ghost, finding the capsule when the ghost is near and finding route for trapped food.

---  
### **Challenges Faced**
---

**Avoiding Ghost**

The first challenge, we faced with implementing A* star was finding the path to the nearest food without avoiding ghost because it does not have any information about it. Thus, we planned to add **penalty** to the way which has a ghost on it. It was established the penalty as 99999, it will take the way with a ghost on it in the worst case. 

In the beginning, it appeared to be operating efficiently, but it was noted that if the Pacman on one or two steps away of the ghost, it was able to kill our Pacman. Therefore, we designed another strategy computing the distance to the ghost. If the distance between the ghost and our agent position is less than 5, we will apply this in A* to add a penalty to the path that near of ghost. So, the Pacman will dodge the ghost way and use another way, such as the picture below. It will take the green path rather than of the red route because the red way has ghost near it. 

![ Screen Shot 2020-10-24 at 10.41.34 pm]( update /select_path/ Screen Shot 2020-10-24 at 10.41.34 pm.png)

**Create our own generate Successor function**

In the beginning, A* was used gameState.generateSucessor() method, but taking too much time. Also, on testing on different other layouts, we got that A* was consuming a time in returning home when there were multiple paths or obstacles to avoid. Moreover, it was exceeded the time limit of 1 second for each move. To handle that situation, we implemented our own generate Successor function. 

gameState.generateSucessor() method returns a gameState object, but what we really need is just location for pathfinding (x,y), so we replaced gameState.generateSucessor() into more simple function. The function just returns the grid position, it was easy to do because we have a full vision of the map throughout the whole time. In short, we solved the problem by creating our own generate Successor function in A* algorithm.



***
## **Monte Carlo Search Agent**
---

### **Motivation**
---
During implementing the offensive agent, first, we examined the work of the baseline model and noted Pacman agent and their moves to counter the defence agent. On learning the functioning and benefits that monte Carlo algorithm made, that creates a potential solution by avoiding the idea of a deterministic algorithm, which produce similar output utilising the same sequence of state. So Monte Carlo algorithm was used to solve the problem of deterministic by generating a probability distribution. 
 
Monte Carlo Tree Search algorithm aims to select the best possible move from the current state of the tree to maximise the reward. Monte Carlo Tree Search balances the exploitation by exploring the few promising moves for larger potential future reward. It can obtain the best next move to maximise the reward when provided enough iterations. Selecting the best actions by using only the heuristic technique, it seemed a bad idea. So, we used Monte Carlo Tree Search algorithm with combined weights and features to take the next best move.

---
### **Methodology for Algorithm**
---

**Step One:**  At the start of the agent's move, it will create a new tree for next move depending on the current game-state. Every next turn is simulated as a node and every child node expressing sub-sequent potential moves from that new game-state.

**Step Two:**   Monto-Carlo Tree Search iterates into the tree until reaching a certain depth or un-explored state.

**Selection**  if The nodes of the tree are expanded, then one of the child nodes will be chosen.

**Expansion**  when the chosen node is not the final node, it will generate one or more child nodes depends on the availability of actions at the current state.

**Simulation**  A simulated game works until a final state is found.

**Backpropagation** depends on the result obtained from the simulation phase, all nodes will update from start to terminal node. 

To understand the problem, first, we implemented a basic Monte Carlo tree algorithm for accessing a location in a 30 x 30 map doing the best possible track, but without applying extra features and weights to manage the decision. The next step comes into transforms our solution into a probabilistic algorithm which probabilistic decision based on manipulated the features and weights on Pacman/ghost moves.

When implementing our algorithm on the different arbitrary generated grid, it was observed that the Pacman was unable to enter the boundary location for opponent territory. So a new feature was added to solve such circumstance, by enabling Pacman to keep a distance from an opponent agent. This feature weight was increased when a ghost is within a visible position.


When noting that Pacman is attempting to eat maximum food till ghost chasing or killed during the phases, we decided to increase feature weight of ghost location after the Pacman agent eating a certain number of food which will empower it to save the food back to home, therefore granting us an advantage remaining our score good.

---
### **Challenges Faced**
---

* Determining the next best potential action in the given time.

* Determining the suitable tree depth that the agent during calculation does not run out of time. 

*  The agent was unable to move to deep paths when decreasing depth.

*  During estimate of the path on raising a total number of simulations, we Facing time out.

* Determining Features and Weights use based on the situations, how to change the weights to increase or decrease the possibility of the result.


 
 


***
## **Evaluation Metric**
---
Two strategies were submitted for final - a combination of Monte Carlo and Heuristic. The heuristic technique used for returning home after assembling food by using the shortest way. Monte Carlo with features and weights was doing really good in avoiding being killed by the ghost.

It was evaluated our agents toward both baseline and each other by utilising various arbitrary maps and noticed their achievement to assist us in deciding which one is doing best if presented to unseen maps. 


### **Evaluation of MCTS + Heuristic Agent Against Baseline** 
---

|  Layout Used    | MCTS + Heuristic | Baseline Agent | Winning Team  Average Score |
|:--------------:|:------------------------------:|:--------------:|:---------------------------:|
| defaultcapture |               5/5              |       0/5      |             12.4            |
|contest09Capture|               5/5              |       0/5      |             11.4            |
|   alleyCapture |               5/5              |       0/5      |              2.4            |
|  distantCapture|               5/5              |       0/5      |              12.5           |

**Acquiring from above observations:**

* hybrid agent that was implemented acting better than heuristic alone. This might be due to position for our defensive agent in central the map, which helps to save our area efficiency.
* In some layout, the offensive agent was losing many moves attempting to discover the next best action which led to agent stuck and killed quickly by a ghost. 
* our agent do well at eating food and avoiding enemy ghosts.
* It was getting the benefit of capsules in the maze by accessing to food in the deepest trap.

### **Evaluation of MCTS+Heuristic Against MCTS+Heuristic+Strategies** 
---
|MCTS + Heuristic | Winning Team Scare| MCTS + Heuristic+Strategies | Winning Team Scare|
|:--------------:|:------------------------------:|:--------------:|:---------------------------:|
|Staff-team-top win|              3             |     myTeam win    |             17          |

For our final submission, it was improving and adding some strategies such as adding strategies choose random action if there are two best actions to avoid stuck in some areas, also improve some strategy such as getting trap food which theses changes help us to win on staff_top_team.

|  Layout Used    | MCTS + Heuristic | MCTS + Heuristic+Strategies | Winning Team  Average Score |
|:--------------:|:------------------------------:|:--------------:|:---------------------------:|
| defaultcapture |               5/5              |       0/5      |             9.8            |
|contest16Capture|               5/5              |       0/5      |             7.2            |
|   alleyCapture |               4/5              |       0/5      |              2.2           |
| contest19Capture|              5/5              |       0/5     |              5.4          |



**Acquiring from above observations:**

* From the above table, we could obviously notice that combining some strategies assisted in increasing the achievement of our agent.

* In primary submission agent was used MCTS + Heuristic, it was not generalizing well against random layout because it did not have autonomous features.
* The MCTS + Heuristic was doing well in small layout as contrasted to the larger layout
 
* the capsule eating strategy served in consuming more food if the opposing ghost is scared.

* In primary submission, our agent stuck in entry point for the opposit area because it can not be able to select the best action quickly but this it does not occur in final-submission because it added some strategy which helps our agent select random act.

* In the final submission, our agent was eating food in the trap more efficiency.


