## Ford-Fulkerson Algorithm

* Create a package `graph.flow`.
* Create a class `FordFulkerson` under `graph.flow`.
* Create a method `getMaximumFlow` under `FordFulkerson`.
 * `@param graph` a graph.
 * `@param source` the source vertex.
 * `@param target` the target vertex.
 * `@return` the maximum flow from the source to the target vertices.
* Implement the [Ford-Fulkerson Algorithm](http://en.wikipedia.org/wiki/Ford–Fulkerson_algorithm).
 * While there is a path from `source` to `target`, where each edge in the path has a capacity `> 0`,
    * Find the edge with the minimum capacity.
    * Adjust the capacities of all edges by subtracting the minimum capacity.
    * Update the overall flow by adding the minimum capacity.
 * Find the path using depth-first search.  Can we do this with breadth-first search?

## Links
* [Online simplex tool](http://www.zweigmedia.com/RealWorld/simplex.html).

## Quiz
* Prove the maximum flow is equal to the minimum cut capacity.