# Welcome to the Artificially Intelligent Game wiki!

***
## ARTIFICIALLY INTELLIGENT AGENT USING REINFORCEMENT LEARNING

***
### ABSTRACT

An 8x8 grid of tiles contains the following elements in it: player, pit, goal, and wall. The
artificially intelligent agent is the player, and the player can move up/down/left/right. The
aim of the game is to get to the goal, where the agent will receive a numerical reward.
The agent learns to navigate across this grid with the use of reinforcement learning
techniques, specifically Q-learning.


Reinforcement learning involves an agent, a set of states S and a set A of actions per
state. By performing an action a  A{up, down, left, right}, the agent transitions from state
to state. Executing an action in a specific state provides the agent with a reward (a
numerical score).


Q-learning is a reinforcement learning technique used in machine learning. The goal of
Q-Learning is to learn a strategy, which tells an agent what action to take under what
circumstances. It does not require a model of the environment and can handle problems
with stochastic transitions and rewards, without requiring adaptations. We have
implemented a neural network as the Q function, therefore there is no need for a Q-
table/look up table.


The goal of the agent is to maximize its total (future) reward. It does this by adding
the maximum reward attainable from future states to the reward for achieving its current
state, effectively influencing the current action by the potential future reward. This
potential reward is a weighted sum of the expected values of the rewards of all future
steps starting from the current state.


The agent of our artificially intelligent game will be able to reach the goal state in the
least possible steps just like how a human would. Another example of artificially
intelligent agent which was able to apply reinforcement learning is Google’s AlphaGo
which beat a human champion at the game Go which is claimed to be one of the most
complex games.