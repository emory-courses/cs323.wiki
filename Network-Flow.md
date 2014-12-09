## Ford-Fulkerson Algorithm

* Create a package [`graph.flow`](../tree/master/src/main/java/edu/emory/mathcs/cs323/graph/flow).
* Download the [`MaxFlow`](../tree/master/src/main/java/edu/emory/mathcs/cs323/graph/flow/MaxFlow.java) and [`MFAlgorithm`](../tree/master/src/main/java/edu/emory/mathcs/cs323/graph/flow/MFAlgorithm.java) classes.
* Create a class `FordFulkerson` under `graph.flow`.
 * Inherit the `MFAlgorithm` interface.
* Override the method `getMaximumFlow` under `FordFulkerson` by implementing the [Ford-Fulkerson](http://en.wikipedia.org/wiki/Ford–Fulkerson_algorithm) algorithm.
 * `@param graph` a graph.
 * `@param source` the source vertex.
 * `@param target` the target vertex.
 * `@return` the maximum flow from the source to the target vertices.
 * Find each augmenting path using depth-first search.

## Links
* [Online simplex tool](http://www.zweigmedia.com/RealWorld/simplex.html).

## Quiz
* Prove the maximum flow is equal to the minimum cut capacity.