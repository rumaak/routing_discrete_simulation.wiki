### Algorithms
This work is a specific implementation of more general approach called [Discrete-event simulation](https://en.wikipedia.org/wiki/Discrete-event_simulation).

To compute static routing tables, [Floyd-Warshall](https://en.wikipedia.org/wiki/Floyd%E2%80%93Warshall_algorithm) algorithm is used.

#### Discussion
For discrete simulation itself, I am not aware of similar approaches offering what we need.

Floyd-Warshall algorithm is one of several algorithms for computing shortest path in graph. Other such algorithms are for example [Bellman-Ford](https://en.wikipedia.org/wiki/Bellman%E2%80%93Ford_algorithm) algorithm or [Dijkstra](https://en.wikipedia.org/wiki/Dijkstra%27s_algorithm) algorithm. The reason I chose Floyd-Warshall algorithm was because I needed to know shortest path for all pairs of vertices in graph - this algorithm does just that and is very simple. Other algorithms have to be modified (because they compute shortest path from single vertex to all others) and are generally not that simple.