## **Pokemon Assignment :**

**We are iterating through the pokemons and choosing the best Agent for it by a few conditions :**

- If the agent is not doing anything we will run a simple shortest_path algorithem from the agent src node to the pokemon src node and get a mininum value 
  of time it takes him to get there for each agent getting the best agent for the job

- If our agent is currently going towards a pokemon we will get the pokemon edge and run a "simulation" by getting every permutaion of the pokemon list and  
  run a shortest_path between each pokemon dest edge to another pokemon src edge, by that we will get the path of the current list permuation and we will 
  check the agent position and do a shortest_path towards the first element of the list and get the time it takes him to do the entire path of the current 
  permutation

- After doing both checks for every agent wether hes not going towards a pokemon or is on a path towards a pokemon we will assign to the agent that gave us 
  the minimum time given and update his path.