## Search Interface

* Create a package [`edu.emory.mathcs.cs323.search`](../tree/master/src/main/java/edu/emory/mathcs/cs323/search).
* Create an interface [`ISearch`](../tree/master/src/main/java/edu/emory/mathcs/cs323/search/ISearch.java) under `search`.
 * Make a generic type `T extends`[`Comparable<T>`](http://docs.oracle.com/javase/8/docs/api/java/lang/Comparable.html).
* Declare an abstract method `search`.
 * `@param list` a list containing zero to many keys.
 * `@param key` a key to be searched.
 * `@return` the index of the key in the list if exists; otherwise, a negative integer.

## Linear and Binary Search

* Create classes [`LinearSearch`](../tree/master/src/main/java/edu/emory/mathcs/cs323/search/LinearSearch.java) and [`BinarySearch`](../tree/master/src/main/java/edu/emory/mathcs/cs323/search/BinarySearch.java) under `search`.
 * Implement `ISearch`.
 * Make a generic type `T extends`[`Comparable<T>`].
* Override the `search` method in each class for [linear](http://en.wikipedia.org/wiki/Linear_search) and [binary](http://en.wikipedia.org/wiki/Binary_search_algorithm) search.
 * For binary search, assume that the input list is sorted in ascending order.


## Evaluation

* Assess `LinearSearch` and `BinarySearch` using:
 * [`SearchTest#testAccuracy()`](../tree/master/src/test/java/edu/emory/mathcs/cs323/search/SearchTest.java).
* Compare the speeds of `LinearSearch` and `BinarySearch` using:
 * [`SearchTest#compareSpeed()`](../tree/master/src/test/java/edu/emory/mathcs/cs323/search/SearchTest.java).

## Exercise

* Imagine that the following condition didn't exist in [`BinarySearch`](../tree/master/src/main/java/edu/emory/mathcs/cs323/search/BinarySearch.java) (lines 45-46).

   ```
   if (beginIndex > endIndex)
     return -1;
   ```

* Give a list of integers containing more than one key, sorted in ascending order, that would make `BinarySearch` throw an exception or an error.  Explain why this would be thrown.