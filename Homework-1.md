## Introspective sort

[Quicksort](http://en.wikipedia.org/wiki/Quicksort) runs fast in general but it still cannot avoid the O(*n^2*) complexity for the worst case.  On the other hand, [Heapsort](http://en.wikipedia.org/wiki/Heapsort) runs slightly slower than Quicksort in general but is guaranteed to run in O(*n* log *n*) for all cases.  Introspective sort ([Introsort](http://en.wikipedia.org/wiki/Introsort)) is a hybrid between Quicksort and Heapsort that takes advantages of both algorithms.  Here is the idea behind Introsort.
* Start performing Quicksort on the input list.
* For each partition, check if its depth is greater than "2 &middot; floor(log<sub>2</sub>*n*)".
 * If it is, stop Quicksort and start performing Heapsort.
 * If it is not, keep performing Quicksort.

## Task 1 - IntroSort

* Create a class `IntroSort` under [`sort`](../tree/master/src/main/java/edu/emory/mathcs/cs323/sort).
 * Extend the [`AbstractSort`](../tree/master/src/main/java/edu/emory/mathcs/cs323/sort/AbstractSort.java) class.
* Define the `sort` method implementing the Introsort algorithm.
* Ensure your program runs correctly.  I'll perform several unit tests to assess the correctness of your program.
* [`QuickSort`](../tree/master/src/main/java/edu/emory/mathcs/cs323/sort/QuickSort.java), [`HeapSort`](../tree/master/src/main/java/edu/emory/mathcs/cs323/sort/HeapSort.java).

## Task 2 - Speed Comparison

* Create lists of 100, 200, ..., 1000 random comparable keys, keys in ascending order, and keys in descending order (you will end up creating `10*3 = 30` lists).
* For HeapSort, QuickSort, and IntroSort:
 * Measure the time it takes to sort all keys in each list.
 * Repeat this procedure 1K times, and sum the times for each algorithm.
* [`SortTest#compareSpeeds()`](../tree/master/src/test/java/edu/emory/mathcs/cs323/sort/SortTest.java).

## Task 3 - Report

* Explain briefly about your implementation of IntroSort.
* Create tables and charts showing the speed comparisons with respect to the nature of the lists and their sizes.
* Write analysis of the speed comparisons given different conditions.

## Extra Credit

* Use [Shellsort](http://en.wikipedia.org/wiki/Shellsort) instead of [Heapsort](http://en.wikipedia.org/wiki/Heapsort) and compare its performance against other algorithms.  Include the analysis using Shellsort in your report.
* [`ShellSort`](../tree/master/src/main/java/edu/emory/mathcs/cs323/sort/ShellSort.java).
