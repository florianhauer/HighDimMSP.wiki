Welcome to the HighDimMSP wiki!

The algorithm is a path planning algorithm that uses a hierarchical multiscale decomposition of the environment contained in a tree.

Algorithm parameter can be set, the map may not exist and only a predicate can be given (the tree still needs to exists, even if it is empty, as it contains the search space boundaries).


TODO list:
- create hashToKey function, use it instead of the map
- change A* call
- change A* algorithm to use callback function when pulling vertex out of the queue
- change heuristic for A*? inflate?
- use unordered map/set whenever possible (O(log(n)) -> O(1))
