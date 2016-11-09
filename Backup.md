# Priority Queues

## Abstract Priority Queue

* Create a package [`cs323.queue`](../tree/master/src/main/java/edu/emory/mathcs/cs323/queue).
* Create an abstract class [`AbstractPriorityQueue`](../tree/master/src/main/java/edu/emory/mathcs/cs323/queue/AbstractPriorityQueue.java) under `queue`.
 * Make a generic type `T extends Comparable<T>`].
* Declare an abstract method `add`.
 * `@param key` a comparable key to be added.
* Declare an abstract method `removeMax`.
 * `@return` the key with the highest priority.
 * `@throws`[`NoSuchElementException`]
(http://docs.oracle.com/javase/8/docs/api/java/util/NoSuchElementException.html) if the queue is empty.
* Declare an abstract method `size`.
 * `@return` the number of keys in this queue.
* Define a method `isEmpty`.
 * `@return` true if the queue is empty; otherwise, false.

## Eager Priority Queue

* Create a class [`EagerPriorityQueue`](../tree/master/src/main/java/edu/emory/mathcs/cs323/queue/EagerPriorityQueue.java) under `queue`.
 * Extend the `AbstractPriorityQueue` class.
 * Make a generic type `T extends`[`Comparable<T>`].
 * `List<T> l_keys` - contains all keys. 
* Override the `add` method.
 * Insert the key to `l_keys` such that `l_keys` maintains to be in ascending order.
* Override the `removeMax` method.
 * Remove and return the last key in `l_keys`.
* Override the `size` method.
 * `@return` the size of `l_keys`.

## Binary Heap

* Create a class [`BinaryHeap`](../tree/master/src/main/java/edu/emory/mathcs/cs323/queue/BinaryHeap.java) under the `queue` package.
 * Extend the `AbstractPriorityQueue` class.
 * `List<T> l_keys` - contains all keys, including a dummy key at the front.
 * `int n_size` - counts the number of keys in the heap.
* Override the `add` method.
 * Add the key to the end of `l_keys`, and increase `n_size` by 1.
 * Perform [`swim`](http://algs4.cs.princeton.edu/24pq/) (bottom-up reheapify).
* Override the `removeMax` method.
 * Swap the last and the first keys in `l_keys`.
 * Remove and keep the last key in `l_keys`; decrease `n_size` by 1.
 * Perform [`sink`](http://algs4.cs.princeton.edu/24pq/) (top-down reheapify).
* Override the `size` method.
 * `@return` `n_size`.

## Evaluation

* Assess `EagerPriorityQueue` and `BinaryHeap` using:
 * [`PriorityQueueTest#testAccuracy()`](../tree/master/src/test/java/edu/emory/mathcs/cs323/queue/PriorityQueueTest.java).
* Compare the speeds of `EagerPriorityQueue` and `BinaryHeap` using:
 * [`PriorityQueueTest#testSpeed()`](../tree/master/src/test/java/edu/emory/mathcs/cs323/queue/PriorityQueueTest.java).

## Quiz

* Create a class `LastnameHeap` under `queue` (e.g., `ChoiHeap`).
 * Extend the `AbstractPriorityQueue` class.
* Override the `add`, `removeMax`, and `size` methods such that each node takes 3 children instead of 2 (so it becomes a ternary instead of binary tree). You code should look very similar to [`BinaryHeap`](../tree/master/src/main/java/edu/emory/mathcs/cs323/queue/BinaryHeap.java).
* Put `TernaryHeap.java` under `cs323/quiz1`.

# Sort

## Comparison-based Sort

* Create a package [`sort`](../tree/master/src/main/java/edu/emory/mathcs/cs323/sort).
* Put the [`AbstractSort`](../tree/master/src/main/java/edu/emory/mathcs/cs323/sort/AbstractSort.java) class under `sort`.
* Create classes [`SelectionSort`](../tree/master/src/main/java/edu/emory/mathcs/cs323/sort/SelectionSort.java), [`InsertionSort`](../tree/master/src/main/java/edu/emory/mathcs/cs323/sort/InsertionSort.java), [`HeapSort`](../tree/master/src/main/java/edu/emory/mathcs/cs323/sort/HeapSort.java), [`ShellSort`](../tree/master/src/main/java/edu/emory/mathcs/cs323/sort/ShellSort.java), [`MergeSort`](../tree/master/src/main/java/edu/emory/mathcs/cs323/sort/MergeSort.java), [`QuickSort`](../tree/master/src/main/java/edu/emory/mathcs/cs323/sort/QuickSort.java) under `sort`.
 * Extend the `AbstractSort` class.
 * Make a generic type `T extends Comparable<T>`.
* Override the `sort` method in each class by implementing [selection sort](http://en.wikipedia.org/wiki/Selection_sort), [insertion sort](http://en.wikipedia.org/wiki/Insertion_sort), [heap sort](http://en.wikipedia.org/wiki/Heapsort), [shell sort](http://en.wikipedia.org/wiki/Shellsort), [merge sort](http://en.wikipedia.org/wiki/Merge_sort), and [quick sort](http://en.wikipedia.org/wiki/Quicksort).
 * Make sure you use the `compareTo`, `assign` and `swap` methods for all comparisons, array assignments, and swaps, respectively.

## Evaluation

* Assess all sorting algorithms using:
 * [`SortTest#testAccuracy()`](../tree/master/src/test/java/edu/emory/mathcs/cs323/sort/SortTest.java).
* Compare the speeds of all sorting algorithms using:
 * [`SortTest#compareSpeeds()`](../tree/master/src/test/java/edu/emory/mathcs/cs323/sort/SortTest.java).
* Compare the assignments of all sorting algorithms using:
 * [`SortTest#countOperations()`](../tree/master/src/test/java/edu/emory/mathcs/cs323/sort/SortTest.java).

## Quiz

* Create a class `ShellSortHibbard` under `sort`.
 * Extend the `AbstractSort` class.
* Override the `sort` method.
 * Implement the [shell sort](../tree/master/src/main/java/edu/emory/mathcs/cs323/sort/ShellSort.java) algorithm.
 * Use the [`Hibbard`](http://en.wikipedia.org/wiki/Shellsort) sequence for the gaps.
* Compare the performance between `ShellSort` and `ShellSortHibbard` using lists of 100, 200, ..., 1000 random keys for speeds, comparison counts, and assignment counts.

## Abstract Class - Bucket Sort

* Create an abstract class [`AbstractBucketSort`](../tree/master/src/main/java/edu/emory/mathcs/cs323/sort/AbstractBucketSort.java) under the `sort` package.
 * Inherit the [`AbstractSort`](../tree/master/src/main/java/edu/emory/mathcs/cs323/sort/AbstractSort.java) class.
 * Make a generic type `T extends`[`Comparable<T>`](http://docs.oracle.com/javase/8/docs/api/java/lang/Comparable.html).
 * `List<T>[] g_buckets`: the list of buckets.
 * `boolean b_sort`: if `true`, sort each bucket.
* Define a constructor.
 * `@param bucketSize`: the total number of buckets.
 * `@param sort`: if `true`, sort each bucket.
 * Initialize `g_buckets` with empty lists (use [`DSUtils#createEmptyListArray`](../tree/master/src/main/java/edu/emory/mathcs/utils/DSUtils.java)).
 * Initialize the global instance `b_sort` with `sort`.
* Declare an abstract method `getBucketIndex`.
 * `@param key` a comparable key.
 * `@return` the index of the bucket that `key` should be inserted.
* Override the `sort` method.
 * Add all keys in `array` to `g_buckets` using the `getBucketIndex` method.
 * If `b_sort` is `true`, sort each bucket in ascending order.
 * Put all keys in each bucket back to `array`.

## Integer Bucket Sort

* Create a class [`IntegerBucketSort`](../tree/master/src/main/java/edu/emory/mathcs/cs323/sort/IntegerBucketSort.java) under the `sort` package.
 * Inherit the `AbstractBucketSort<Integer>` class.
* Define a constructor.
 * `@param min` the minimum integer (inclusive).
 * `@param max` the maximum integer (exclusive).
 * Call `super` with an appropriate bucket size given `min` and `max`, and `sort = false`.
* Override the `getBucketIndex` method.
 * `@return` the index of the bucket that `key`&isin;[`min`,`max`] should be inserted.

## Radix Sort - Least Significant Digit

* Create a class [`LSDRadixSort`](../tree/master/src/main/java/edu/emory/mathcs/cs323/sort/LSDRadixSort.java) under the `sort` package.
 * Inherit the `AbstractBucketSort<Integer>` class.
* Define a constructor.
 * `@param maxDigit` the maximum number of digits.
 * Call `super` with `bucketSize = 10` and `sort = false`.
* Override the `getBucketIndex` method.
 * `@return` the index of the bucket, where `key` &le; 10<sup>`maxDigit`</sup>.

## Quiz

* Create a class `ProbabilityBucketSort` under the `sort` package.
 * Inherit the `AbstractBucketSort<Double>` class.
* Define a constructor.
 * Call `super` with an appropriate bucket size given the input range of [0, 1), and `sort = true`.
* Override the `getBucketIndex` method.
 * `@return` the index of the bucket that `key`&isin;[0, 1) should be inserted.
* Create a class `ProbabilityBucketSortTest` under the `sort` package, and define a method `test` to evaluate the accuracy of your algorithm using 10 different lists of 100 random double values between 0 and 1.
 * See [`SortTest#testAccuracy`](../tree/master/src/test/java/edu/emory/mathcs/cs323/sort/SortTest.java) and [`Random#nextDouble`](http://docs.oracle.com/javase/8/docs/api/java/util/Random.html).

## Binary Node

* Create a package [`cs323.tree`](../tree/master/src/main/java/edu/emory/mathcs/cs323/tree).
* Download the [`AbstractBinaryNode`](../tree/master/src/main/java/edu/emory/mathcs/cs323/tree/AbstractBinaryNode.java) class and put it under the `tree` package.
* Create a class [`BinaryNode`](../tree/master/src/main/java/edu/emory/mathcs/cs323/tree/BinaryNode.java) under the `tree` package.
 * Inherit the `AbstractBinaryNode` class.
 * Make a generic type `T extends`[`Comparable<T>`](http://docs.oracle.com/javase/8/docs/api/java/lang/Comparable.html).
* Define a constructor.
 * `@param key` the key of this node.

## Binary Search Tree

* Download the [`AbstractBinarySearchTree`](../tree/master/src/main/java/edu/emory/mathcs/cs323/tree/AbstractBinarySearchTree.java) class and put it under the `tree` package.
* Create a class [`BinarySearchTree`](../tree/master/src/main/java/edu/emory/mathcs/cs323/tree/BinarySearchTree.java) under the `tree` package.
 * Inherit the `AbstractBinarySearchTree` class.
 * Make a generic type `T extends`[`Comparable<T>`](http://docs.oracle.com/javase/8/docs/api/java/lang/Comparable.html).
* Override the `createNode` method.
  * `@param key` the key of this node.
  * `@return` a [`BinaryNode`](../tree/master/src/main/java/edu/emory/mathcs/cs323/tree/BinaryNode.java) with the specific key.


## Balanced Binary Search Tree

* Create a package [`cs323.tree.balanced`](../tree/master/src/main/java/edu/emory/mathcs/cs323/tree/balanced).
* Create a class [`AbstractBalancedBinarySearchTree`](../tree/master/src/main/java/edu/emory/mathcs/cs323/tree/balanced/AbstractBalancedBinarySearchTree.java) under the `balanced` package.
* Declare an abstract method `balance`.
 * `@param node` the node to be balanced.
* Override the `add` and `remove` methods.
 * `@param key` the key of the node to be added and removed.
 * Call the `balance` method to keep the tree in balance.
* Define methods `rotateLeft` and `rotateRight`.
 * `@param node` the node to be rotated.
 * Rotate the specific node to left and right.

## AVL Node

* Create a class [`AVLNode`](../tree/master/src/main/java/edu/emory/mathcs/cs323/tree/balanced/AVLNode.java) under the `balanced` package.
 * Inherit the `AbstractBinaryNode` class and set `AVLNode` as the node type.
 * Make a generic type `T extends`[`Comparable<T>`](http://docs.oracle.com/javase/8/docs/api/java/lang/Comparable.html).
 * `int i_height` the height of this node.
* Create a constructor.
 * `@param key` the key of this node.
 * Intialize `i_height` to `1`.
* Define a method `getBalanceFactor`.
 * `@return` height(left-subtree) - height(right-subtree).
* Define a method `resetHeights`.
 * Reset the heights of this node and its ancestors, recursively.
* Override the `setLeftChild` and `setRightChild` methods.
 * `@param node` the child node.
 * Call the `resetHeights` method to update the heights.

## AVL Tree

* Create a class [`AVLTree`](../tree/master/src/main/java/edu/emory/mathcs/cs323/tree/balanced/AVLTree.java) under the `balanced` package.
 * Inherit the `AbstractBalancedBinarySearchTree` class and set `AVLNode` as the node type.
 * Make a generic type `T extends`[`Comparable<T>`](http://docs.oracle.com/javase/8/docs/api/java/lang/Comparable.html).
* Override the `createNode` method.
  * `@return` a [`AVLNode`](../tree/master/src/main/java/edu/emory/mathcs/cs323/tree/balanced/AVLNode.java) with the specific key.
* Override the `rotateLeft` and `rotateRight` methods.
 * `@param node` the node to be rotated.
 * Call the `node.resetHeights` method to update the heights.
* Override the `balance` method.
 * `@param node` the node to be balanced.
 * Read [AVL tree](http://en.wikipedia.org/wiki/AVL_tree).

## Red-Black Node

* Create a class [`RedBlackNode`](../tree/master/src/main/java/edu/emory/mathcs/cs323/tree/balanced/RedBlackNode.java) under the `balanced` package.
 * Inherit `AbstractBinaryNode` and set `RedBlackNode` as the node type.
 * Make a generic type `T extends`[`Comparable<T>`](http://docs.oracle.com/javase/8/docs/api/java/lang/Comparable.html).
 * `boolean b_red` `true` if this node is red; otherwise, `false`.
* Create a constructor.
 * `@param key` the key of this node.
 * Intialize `b_red` to `true`.
* Define methods `isRed` and `isBlack`.
 * `@return` `true` if this node is red and black.
* Define methods `setToRed` and `setToBlack`.
 * Set this node to red and black.

## Red-Black Tree

* Create a class [`RedBlackTree`](../tree/master/src/main/java/edu/emory/mathcs/cs323/tree/balanced/RedBlackTree.java) under the `balanced` package.
 * Inherit `AbstractBalancedBinarySearchTree` and set `RedBlackNode` as the node type.
 * Make a generic type `T extends`[`Comparable<T>`](http://docs.oracle.com/javase/8/docs/api/java/lang/Comparable.html).
* Override the `createNode` method.
  * `@return` a [`RedBlackNode`](../tree/master/src/main/java/edu/emory/mathcs/cs323/tree/balanced/RedBlackNode.java) with the specific key.
* Override the `balance` method.
 * `@param node` the node to be balanced.
 * Read [Red-Black tree](http://en.wikipedia.org/wiki/Red–black_tree).

## Fibonacci Sequence

* Create a package [`cs323.dynamic.fibonacci`](../tree/master/src/main/java/edu/emory/mathcs/cs323/dynamic/fibonacci).
* Download the [`AbstractFibonacci`](../tree/master/src/main/java/edu/emory/mathcs/cs323/dynamic/fibonacci/AbstractFibonacci.java) class and put it under `fibonacci`.
* Create classes [`RFibonacci`](../tree/master/src/main/java/edu/emory/mathcs/cs323/dynamic/fibonacci/RFibonacci.java), [`LFibonacci`](../tree/master/src/main/java/edu/emory/mathcs/cs323/dynamic/fibonacci/LFibonacci.java), [`DFibonacci`](../tree/master/src/main/java/edu/emory/mathcs/cs323/dynamic/fibonacci/DFibonacci.java) under `fibonacci`.
 * Extend `AbstractFibonacci`.
* Override the `get2p` method under `RFibonacci`, `LFibonacci`, `DFibonacci` using recursion, dynamic programming, and a loop, respectively.
 * `@param k` must be greater than 1.
 * `@return` the `k`'th Fibonacci number.

## Tower of Hanoi

* Create a package [`cs323.dynamic.hanoi`](../tree/master/src/main/java/edu/emory/mathcs/cs323/dynamic/hanoi).
* Download the [`AbstractHanoi`](../tree/master/src/main/java/edu/emory/mathcs/cs323/dynamic/hanoi/AbstractHanoi.java) class and put it under `hanoi`.
* Create classes [`RHanoi`](../tree/master/src/main/java/edu/emory/mathcs/cs323/dynamic/hanoi/RHanoi.java) and [`DHanoi`](../tree/master/src/main/java/edu/emory/mathcs/cs323/dynamic/hanoi/DHanoi.java) under `hanoi`.
 * These classes extend `AbstractHanoi`.
* Override the `solve` method under `RHanoi` and `DHanoi` using recursion and dynamic programming, respectively.
 * `@param n` the total number of rings.
 * `@param source` the source tower.
 * `@param intermediate` the intermediate tower.
 * `@param destination` the destination tower.
 * `@return` a list of steps to move all rings from `source` to `destination`.

## Longest Common Subsequence

* Create a package [`cs323.dynamic.lcs`](../tree/master/src/main/java/edu/emory/mathcs/cs323/dynamic/lcs).
* Download the [`AbstractLCS`](../tree/master/src/main/java/edu/emory/mathcs/cs323/dynamic/lcs/AbstractLCS.java) class and put it under `lcs`.
* Create classes [`RLCS`](../tree/master/src/main/java/edu/emory/mathcs/cs323/dynamic/lcs/RLCS.java) and [`DLCS`](../tree/master/src/main/java/edu/emory/mathcs/cs323/dynamic/lcs/DLCS.java) under `lcs`.
 * These classes extend `AbstractLCS`.
* Override the `solve` method under `RLCS` and `DLCS` using recursion and dynamic programming, respectively.
 * `@param c` the first array of characters.
 * `@param d` the second array of characters.
 * `@param i` the index of `c` to be compared.
 * `@param j` the index of `d` to be compared.
 * `@return` a longest common sequence of the specific strings `c` and `d`.

## Knapsack Problem

* Create a package [`cs323.dynamic.knapsack`](../tree/master/src/main/java/edu/emory/mathcs/cs323/dynamic/knapsack).
* Download the [`AbstractKnapsack`](../tree/master/src/main/java/edu/emory/mathcs/cs323/dynamic/knapsack/AbstractKnapsack.java) class and put it under `lcs`.
* Create classes [`RKnapsack`](../tree/master/src/main/java/edu/emory/mathcs/cs323/dynamic/knapsack/RKnapsack.java) and [`DKnapsack`](../tree/master/src/main/java/edu/emory/mathcs/cs323/dynamic/knapsack/DKnapsack.java) under `knapsack`.
 * These classes extend `AbstractKnapsack`.
* Override the `solve` method under `RKnapsack` and `DKnapsack` using recursion and dynamic programming, respectively.
 * `@param items` items to be entered into the knapsack.
 * `@param maxWeight` the maximum weight that the knapsack can hold.
 * `@return` a list of items maximizing the total value given `items` and `maxWeight`.

## Quiz

* For each k, how many times are the following methods called recursively?
 * [`RHanoi#solve(List<String> int, char, char, char)`](../tree/master/src/main/java/edu/emory/mathcs/cs323/dynamic/hanoi/RHanoi.java).
 * [`DHanoi#solve(List<String>, int, char, char, char, Map<String,int[]>)`](../tree/master/src/main/java/edu/emory/mathcs/cs323/dynamic/hanoi/DHanoi.java).
* Is there any clear pattern between k and the number of the method calls in each class?  Explain the pattern if there is one.

## Spanning Tree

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

## Ford-Fulkerson Algorithm

* Create a package [`graph.flow`](../tree/master/src/main/java/edu/emory/mathcs/cs323/graph/flow).
* Download the [`MaxFlow`](../tree/master/src/main/java/edu/emory/mathcs/cs323/graph/flow/MaxFlow.java) and [`MFAlgorithm`](../tree/master/src/main/java/edu/emory/mathcs/cs323/graph/flow/MFAlgorithm.java) classes.
* Create a class `FordFulkerson` under `graph.flow`.
 * Inherit the `MFAlgorithm` interface.
* Override the `getMaximumFlow` method under `FordFulkerson`.
 * `@param graph` a graph.
 * `@param source` the source vertex.
 * `@param target` the target vertex.
 * `@return` the maximum flow from the source to the target vertices.
 * Find each augmenting path using depth-first search.
 * [Ford-Fulkerson](http://en.wikipedia.org/wiki/Ford–Fulkerson_algorithm).

## Links
* [Online simplex tool](http://www.zweigmedia.com/RealWorld/simplex.html).

## Quiz
* Prove the maximum flow is equal to the minimum cut capacity.