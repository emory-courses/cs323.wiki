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