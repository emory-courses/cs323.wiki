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
