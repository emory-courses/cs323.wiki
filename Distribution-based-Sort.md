## Reading

* [Bucket sort](http://en.wikipedia.org/wiki/Bucket_sort).
* [Radix sort](http://en.wikipedia.org/wiki/Radix_sort).

## Exercise

* [Source codes](../tree/master/src/main/java/edu/emory/mathcs/cs323/sort/distribution).
* [Unit tests](../tree/master/src/test/java/edu/emory/mathcs/cs323/sort).

## Quiz

* Create a class `MSDRadix` under [`edu.emory.mathcs.cs323.distribution`](../tree/master/src/main/java/edu/emory/mathcs/cs323/sort/distribution) extending [`BucketSort`](../tree/master/src/main/java/edu/emory/mathcs/cs323/sort/distribution/BucketSort.java).
* `MSDRadix` must sort the most significant digit first, the 2nd most significant digit, and so on. Feel free to use the code in [`LSDRadix`](../tree/master/src/main/java/edu/emory/mathcs/cs323/sort/distribution/LSDRadix.java).
* Run the [unit test](../tree/master/src/test/java/edu/emory/mathcs/cs323/sort/SortTest.java) and make sure your sorting algorithms perform accurately.
* Compare the speed between `LSDRadix` and `MSDRadix` using the [unit test](../tree/master/src/test/java/edu/emory/mathcs/cs323/sort/SortTest.java). Write a report about the speed comparison and save it as `quiz3.pdf`.