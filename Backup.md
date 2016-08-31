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