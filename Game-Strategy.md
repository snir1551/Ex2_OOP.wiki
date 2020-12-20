Before we start the game, sort the Pokemon by value and put them in the array,
We then place the agents next to the highest value Pokemon, (where each agent takes from the array a different Pokemon in a gradual index ie for example Agent # 0 chooses Pokemon # 0, Agent # 1 chooses Pokemon # 1, etc.

Then, the agents start moving towards the nearest Pokemon by the shortestPath algorithm which is calculating the shortest route to the next Pokemon.

All agents that need to be updated in terms of the following target, the algorithm works like this:
The algorithm selects the minimum sleep from among all the agents, and according to this we make a sleep mode.
If the minimum sleep is less than 200, then it takes 200 for sleep.