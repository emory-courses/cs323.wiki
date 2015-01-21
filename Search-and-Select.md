## Search Interface

* Create a package [`search`](../tree/master/src/main/java/edu/emory/mathcs/cs323/search).
* Create an interface [`ISearch`](../tree/master/src/main/java/edu/emory/mathcs/cs323/search/ISearch.java) under `search`.
 * Make a generic type `T extends`[`Comparable<T>`](http://docs.oracle.com/javase/8/docs/api/java/lang/Comparable.html).
* Declare an abstract method `search`.
 * `@param list` a list containing zero to many keys.
 * `@param key` a key to be searched.
 * `@return` the index of the key in the list if exists; otherwise, a negative integer.

## Linear and Binary Search

* Create classes [`LinearSearch`](https://github.com/jdchoi77/emory-courses/blob/master/src/main/java/edu/emory/mathcs/cs323/search/LinearSearch.java) and [`BinarySearch`](https://github.com/jdchoi77/emory-courses/blob/master/src/main/java/edu/emory/mathcs/cs323/search/BinarySearch.java) under the `search` package.
 * Inherit the `ISearch` interface.
 * Make a generic type `T extends`[`Comparable<T>`](http://docs.oracle.com/javase/8/docs/api/java/lang/Comparable.html).
* Override the `search` method in each class for [linear](http://en.wikipedia.org/wiki/Linear_search) and [binary](http://en.wikipedia.org/wiki/Binary_search_algorithm) search.
 * For binary search, assume that the input list is sorted in ascending order.

## Accuracy Test

* Create a list of comparable keys (e.g., Integer).
 * For linear and binary search, the keys are in random and ascending order, respectively (make sure the list consists of redundant keys).
* Test if the `search` method in [`LinearSearch`](https://github.com/jdchoi77/emory-courses/blob/master/src/main/java/edu/emory/mathcs/cs323/search/LinearSearch.java) and [`BinarySearch`](https://github.com/jdchoi77/emory-courses/blob/master/src/main/java/edu/emory/mathcs/cs323/search/BinarySearch.java):
 * Returns the correct indexes for all keys in the list.
 * Returns a negative integer for any key not in the list.
* [`SearchTest#testAccuracy()`](https://github.com/jdchoi77/emory-courses/blob/master/src/test/java/edu/emory/mathcs/cs323/search/SearchTest.java).

## Speed Test

* Create 10 lists of sizes 100, 200, ..., 1000 of random integers in ascending order.
* For each list, search for 1M random integers.
 * For each algorithm, measure the time it takes to search the 1M integers.
 * Make sure both algorithms are searching for the same list of random integers.
* [`SearchTest#testSpeed()`](https://github.com/jdchoi77/emory-courses/blob/master/src/test/java/edu/emory/mathcs/cs323/search/SearchTest.java).

## Quiz

* Imagine that the following condition didn't exist in [`BinarySearch`](https://github.com/jdchoi77/emory-courses/blob/master/src/main/java/edu/emory/mathcs/cs323/search/BinarySearch.java) (lines 43, 44).
```
if (beginIndex > endIndex)
  return -1;
```
* What kind of exception or error would this program throw if an empty list were passed to the `search` method?
* Give a list with more than one comparable key, sorted in ascending order, that would make this program throw a different kind of exception or error.  Explain why this would be thrown.