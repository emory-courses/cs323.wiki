## Search Interface

* Create a package [`search`](../tree/master/src/main/java/edu/emory/mathcs/cs323/search).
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

## Select Abstract Class

* Create a package [`select`](../tree/master/src/main/java/edu/emory/mathcs/cs323/select).
* Create an abstract class [`AbstractSelect`](../tree/master/src/main/java/edu/emory/mathcs/cs323/select/AbstractSelect.java) under `select`.
 * Make a generic type `T extends`[`Comparable<T>`](http://docs.oracle.com/javase/8/docs/api/java/lang/Comparable.html).
* Declare an abstract method `select`.
 * `@param list` a list of unsorted keys.
 * `@param k` the k'th maximum key to search.
 * `@return` the k'th maximum key in the list.
 * `@throws`[`IllegalArgumentException`](http://docs.oracle.com/javase/8/docs/api/java/lang/IllegalArgumentException.html) if the size of the list is smaller than `k`.

## Dumb Select

* Create a class [`DumbSelect`](../tree/master/src/main/java/edu/emory/mathcs/cs323/select/DumbSelect.java) under `select`.
 * Extend `AbstractSelect`.
 * Make a generic type `T extends`[`Comparable<T>`]
* Override the `select` method in the class.
 * Make a copy of the input list.
 * Find and remove the maximum key from the copied list.
 * Repeat this procedure `k` times, and return the last maximum key.

## Smart Select

* Create a class [`SmartSelect`](../tree/master/src/main/java/edu/emory/mathcs/cs323/select/SmartSelect.java) under `select`.
 * Extend `AbstractSelect`.
 * Make a generic type `T extends`[`Comparable<T>`]
* Override the `select` method in the class.
 * Create a new empty list, `maxK`.
 * For each key in the input list,
   * Add the key to `maxK`.
    * If the size of `maxK` is greater than `k`, remove the minimum key in `maxK`.
  * Return the minimum key in `maxK`.

## Accuracy Test

* Assess `LinearSearch` and `BinarySearch` using:
 * [`SearchTest#testAccuracy()`](../tree/master/src/test/java/edu/emory/mathcs/cs323/search/SearchTest.java).
* Assess `DumbSelect` and `SmartSelect` using:
 * [`SelectTest#testAccuracy()`](../tree/master/src/test/java/edu/emory/mathcs/cs323/search/SelectTest.java).

## Speed Comparison

* Compare the speeds of `LinearSearch` and `BinarySearch` using:
 * [`SearchTest#compareSpeed()`](../tree/master/src/test/java/edu/emory/mathcs/cs323/search/SearchTest.java).
* Compare the speeds of `DumbSelect` and `SmartSelect` using:
 * [`SelectTest#compareSpeed()`](../tree/master/src/test/java/edu/emory/mathcs/cs323/search/SelectTest.java).

## Quiz

* Imagine that the following condition didn't exist in [`BinarySearch`](../tree/master/src/main/java/edu/emory/mathcs/cs323/search/BinarySearch.java) (lines 45-46).
```
if (beginIndex > endIndex)
  return -1;
```
* Give a list of integers containing more than one key, sorted in ascending order, that would make `BinarySearch` throw a different kind of exception or error.  Explain why this would be thrown.