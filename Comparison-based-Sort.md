## Reading

* [Selection sort](https://en.wikipedia.org/wiki/Selection_sort).
* [Insertion sort](https://en.wikipedia.org/wiki/Insertion_sort).
* [Heap sort](https://en.wikipedia.org/wiki/Heapsort).
* [Shell sort](https://en.wikipedia.org/wiki/Shellsort).

## Exercise

* [Source codes](../tree/master/src/main/java/edu/emory/mathcs/cs323/sort/comparison).
* [Unit tests](../tree/master/src/test/java/edu/emory/mathcs/cs323/sort).

## Quiz

* Create classes `ShellSortPratt` and `ShellSortHibbard` under [`edu.emory.mathcs.cs323.sort.comparison`](../tree/master/src/main/java/edu/emory/mathcs/cs323/sort/comparison) extending [`ShellSort`](../tree/master/src/main/java/edu/emory/mathcs/cs323/sort/comparison/ShellSort.java).
* `ShellSortPratt` and `ShellSortHibbard` must use the Pratt and Hibbard sequences, respectively. Feel free to use the code in [`ShellSortKnuth`](../tree/master/src/main/java/edu/emory/mathcs/cs323/sort/comparison/ShellSortKnuth.java):
 * Pratt: successive numbers of the form 2<sup><i>p</i></sup>3<sup><i>q</i></sup> (1, 2, 3, 4, 6, 8, 9, 12, ...)
 * Hibbard: 2<sup><i>k</i></sup> - 1 (1, 3, 7, 15, 31, 63, ...)
* Run the [unit test](../tree/master/src/test/java/edu/emory/mathcs/cs323/sort/SortTest.java) and make sure your sorting algorithms perform accurately.
* Compare the speed between `ShellSortPratt`, `ShellSortHibbard`, and `ShellSortKnuth` using the [unit test](../tree/master/src/test/java/edu/emory/mathcs/cs323/sort/SortTest.java). Write a report about the speed comparison and save it as `quiz2.pdf`.