## Merge Sort Revisited

[Mergesort](http://en.wikipedia.org/wiki/Mergesort) should run fast in theory but it shows a slower speed compared to the other advanced sorting algorithms (e.g, Heapsort, Shellsort, Quicksort) because of the cost coming from assignments.  Your task is to modify [`MergeSort`](../tree/master/src/main/java/edu/emory/mathcs/cs323/sort/MergeSort.java) such that it supports 1. in-place assignments, 2. multi-threads.

## Task 1 - In-place Mergesort

* Create a class `LastnameMergeSortInPlace` under [`sort`](../tree/master/src/main/java/edu/emory/mathcs/cs323/sort) (e.g., `ChoiMergeSortInPlace`).
 * Extend the [`AbstractSort`](../tree/master/src/main/java/edu/emory/mathcs/cs323/sort/AbstractSort.java) class.
* Define the `sort` method implementing the in-place Mergesort algorithm. There are many Java implementations of this algorithm in the Internet. Take a look at this [page](http://penguin.ewu.edu/cscd300/Topic/AdvSorting/MergeSorts/InPlace.html) and see how you should adapt the algorithm in our architecture.
* Ensure your program runs correctly.  I'll perform several unit tests to assess the correctness of your program.
* [`MergeSort`](../tree/master/src/main/java/edu/emory/mathcs/cs323/sort/MergeSort.java).

## Task 2 - Mergesort using Threads

* Create a class `LastnameMergeSortMultiThreads` under [`sort`](../tree/master/src/main/java/edu/emory/mathcs/cs323/sort) (e.g., `ChoiMergeSortMultiThreads`).
 * Extend the [`AbstractSort`](../tree/master/src/main/java/edu/emory/mathcs/cs323/sort/AbstractSort.java) class.
* Define the `sort` method implementing Mergesort using multi-threads. There are many Java implementations of this algorithm in the Internet. Take a look at this [page](http://penguin.ewu.edu/cscd300/Topic/AdvSorting/MergeSorts/InPlace.html) and see how you should adapt the algorithm in our architecture.
* Ensure your program runs correctly.  I'll perform several unit tests to assess the correctness of your program.
* [`MergeSort`](../tree/master/src/main/java/edu/emory/mathcs/cs323/sort/MergeSort.java).

## Task 3 - Speed Comparison

* Create lists of 100, 200, ..., 1000 random comparable keys, keys in ascending order, and keys in descending order (you will end up creating `10*3 = 30` lists).
* For HeapSort, QuickSort, and IntroSort:
 * Measure the time it takes to sort all keys in each list.
 * Repeat this procedure 1K times, and sum the times for each algorithm.
* [`SortTest#compareSpeeds()`](../tree/master/src/test/java/edu/emory/mathcs/cs323/sort/SortTest.java).

## Task 4 - Report

* Explain briefly about your implementation of IntroSort.
* Create tables and charts showing the speed comparisons with respect to the nature of the lists and their sizes.
* Write analysis of the speed comparisons given different conditions.

## Extra Credit

* Use [Shellsort](http://en.wikipedia.org/wiki/Shellsort) instead of [Heapsort](http://en.wikipedia.org/wiki/Heapsort) and compare its performance against other algorithms.  Include the analysis using Shellsort in your report.
* [`ShellSort`](../tree/master/src/main/java/edu/emory/mathcs/cs323/sort/ShellSort.java).