## Reading

* [Shortest path problem](https://en.wikipedia.org/wiki/Shortest_path_problem).
* [Dijkstra's algorithm](https://en.wikipedia.org/wiki/Dijkstra%27s_algorithm).
* [A* search algorithm](https://en.wikipedia.org/wiki/A*_search_algorithm).

## Exercise

* [Source codes](../tree/master/src/main/java/edu/emory/mathcs/cs323/graph/path).
* [Unit tests](../tree/master/src/test/java/edu/emory/mathcs/cs323/graph/path).

## Quiz

* Prove the soundness of Dijkstra's algorithm using induction.
* Write a report that includes your proof and save it as `quiz9.pdf`. Submit your report to https://canvas.emory.edu/courses/18911/assignments/18194

### Proof by Induction

* Let `S` be the set of all vertices on the shortest path found by [Dijkstra’s algorithm](../tree/master/src/main/java/edu/emory/mathcs/cs323/graph/path/Dijkstra.java).
* Prove that the `distances[u]` is the minimum length between the vertex `u` and the target vertex `t`.
* Base case
 * When `|S| = 1`, it is true.
* Induction case
 * Assume that it is true for `|S| = k > 1`.
 * Fill the rest!