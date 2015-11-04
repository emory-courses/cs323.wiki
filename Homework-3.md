# Word Clustering

Your task is to apply minimum spanning tree algorithms to cluster similar words together in vector space.  Here are the steps to follow.

## Preparation
* Download [word vectors](http://www.mathcs.emory.edu/~choi/courses/cs323/dat/word_vectors.txt).
* Download the [`MSTWord.java`](../tree/master/src/main/java/edu/emory/mathcs/cs323/graph/span/MSTWord.java) and rename it to `MSTLastname` (e.g., `MSTChoi`).


* Create a class `MSTLastname` (e.g., `MSTChoi`)  [`MSTAll`](../tree/master/src/main/java/edu/emory/mathcs/cs323/graph/span/MSTWord.java) interface.
* Override the `getMinimumSpanningTrees` method in `MSTLastname`.
 * Pick either [Prim's](http://en.wikipedia.org/wiki/Prim's_algorithm) or [Kruskal's](http://en.wikipedia.org/wiki/Kruskal's_algorithm) algorithm for finding minimum spanning trees.
 * `@param graph` an undirected graph containing zero to many spanning trees.
 * `@return` list of all minimum spanning trees.
* Use the [`SpanningTree`](../tree/master/src/main/java/edu/emory/mathcs/cs323/graph/span/SpanningTree.java), [`Graph`](../tree/master/src/main/java/edu/emory/mathcs/cs323/graph/Graph.java), [`Edge`](../tree/master/src/main/java/edu/emory/mathcs/cs323/graph/Edge.java) classes without modifying.
* Submit `MSTLastname.java` and a report explaining your logic of generating all minimum spanning trees.

## Notes

* Test your code with graphs consisting of zero to many spanning trees.
* Your output must include only minimum spanning trees.
* Your output should not include redundant trees.  For example, if there are three vertices, 0, 1, and 2, {0 -> 1, 0 -> 2} is considered the same as {0 -> 1, 0 <- 2} or {0 <- 1, 0 -> 2} or {0 <-1, 0 <- 2}.