## Spanning Tree

* [Binary search tree](https://en.wikipedia.org/wiki/Binary_search_tree).

## Exercise

* [Source codes](../tree/master/src/main/java/edu/emory/mathcs/cs323/tree).
* [Unit tests](../tree/master/src/test/java/edu/emory/mathcs/cs323/tree).


* Create a package [`cs323.graph`](https://github.com/emory-courses/cs323/tree/master/src/main/java/edu/emory/mathcs/cs323/graph).
* Download the [`Graph`](https://github.com/emory-courses/cs323/blob/master/src/main/java/edu/emory/mathcs/cs323/graph/Graph.java) and [`Edge`](https://github.com/emory-courses/cs323/blob/master/src/main/java/edu/emory/mathcs/cs323/graph/Edge.java) classes and put it under `graph`.
* Create a package [`cs323.graph.span`](https://github.com/emory-courses/cs323/tree/master/src/main/java/edu/emory/mathcs/cs323/graph/span).
* Download the [`SpanningTree`](https://github.com/emory-courses/cs323/blob/master/src/main/java/edu/emory/mathcs/cs323/graph/span/SpanningTree.java) class and put it under `span`.
* Download the [`MSTAlgorithm`](https://github.com/emory-courses/cs323/blob/master/src/main/java/edu/emory/mathcs/cs323/graph/span/MSTAlgorithm.java) interface and put it under `span`.

## Minimum Spanning Tree

* Create classes [`MSTPrim`](https://github.com/emory-courses/cs323/blob/master/src/main/java/edu/emory/mathcs/cs323/graph/span/MSTPrim.java), [`MSTKruskal`](https://github.com/emory-courses/cs323/blob/master/src/main/java/edu/emory/mathcs/cs323/graph/span/MSTKruskal.java), and [`MSTEdmonds`](https://github.com/emory-courses/cs323/blob/master/src/main/java/edu/emory/mathcs/cs323/graph/span/MSTEdmonds.java) under [`span`](https://github.com/emory-courses/cs323/tree/master/src/main/java/edu/emory/mathcs/cs323/graph/span).
 * Inherit the [`MSTAlgorithm`](https://github.com/emory-courses/cs323/blob/master/src/main/java/edu/emory/mathcs/cs323/graph/span/MSTAlgorithm.java) interface.
* Override the `getMinimumSpanningTree` method in each class by implementing [Prim's](http://en.wikipedia.org/wiki/Prim's_algorithm), [Kruskal's](http://en.wikipedia.org/wiki/Kruskal's_algorithm), and [Chu–Liu-Edmonds'](http://en.wikipedia.org/wiki/Edmonds'_algorithm) algorithms, respectively.
 * `@param graph` a graph containing at least one spanning tree.
 * `@return` a minimum spanning tree.

## Prim's Algorithm

1. Pick a vertex.
1. Put the picked vertex to a `set` and add all its incoming edges to a [`priority queue`](http://docs.oracle.com/javase/8/docs/api/java/util/PriorityQueue.html) using their weights.
1. Remove the minimum edge in the `queue` and check if the `set` contains the source of this edge.
1. If the set contains the source, add the edge to a [`tree`](https://github.com/emory-courses/cs323/blob/master/src/main/java/edu/emory/mathcs/cs323/graph/span/SpanningTree.java).
 1. If all edges in the `tree` form a spanning tree, return the `tree`.
 1. Otherwise, go to #2 by picking the source of the edge.
1. Go to #3 unless the `queue` is empty.

## Kruskal's Algorithm

1. Create a `forest` in which each `set` consists of each vertex in the graph.
1. Create a [`priority queue`](http://docs.oracle.com/javase/8/docs/api/java/util/PriorityQueue.html) containing all edges in the graph.
1. Remove the minimum edge in the `queue` and check if the source and the target belong to the same `set` in the `forest`.
 1. If the source and the target do not belong to the same `set`, add the edge to a [`tree`](https://github.com/emory-courses/cs323/blob/master/src/main/java/edu/emory/mathcs/cs323/graph/span/SpanningTree.java) and merge the source and the target sets.
 1. If all edges in the `tree` form a spanning tree, return the `tree`.
1. Go to #3 unless the `queue` is empty.

## Chu–Liu-Edmonds’ Algorithm

1. Initially, every vertex is considered a tree.
1. For each tree, keep 1 incoming edge with the minimum weight.
1. If there is no cycle, go to #5.
1. If there is a cycle, merge trees with the cycle into one and update scores for all incoming edges to this tree, and goto #2.
1. For each vertex in the tree, add the weight of its outgoing edge to its incoming edges not in the tree.
Break all cycles by removing edges that cause multiple parents.

## Quiz 6

* Give a graph where Prim's and Kruskal's algorithms generate different kinds of minimum spanning trees.  Explain how these trees are generated.  If you cannot find an example, explain why these algorithms always generate the same minimum spanning tree given any graph.

## Quiz 7

* What is the worst-case complexity of Chu–Liu-Edmonds’ Algorithm when `V` is the number of vertices and `E` is the number of edges in a graph?  Explain how you come up with this complexity.