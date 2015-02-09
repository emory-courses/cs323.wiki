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