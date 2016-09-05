## Reading

* [Binary search tree](https://en.wikipedia.org/wiki/Binary_search_tree).
* [AVL tree](https://en.wikipedia.org/wiki/AVL_tree).
* [Red-Black tree](https://en.wikipedia.org/wiki/Red–black_tree).

## Exercise

* [Source codes](../tree/master/src/main/java/edu/emory/mathcs/cs323/tree).
* [Unit tests](../tree/master/src/test/java/edu/emory/mathcs/cs323/tree).

## Quiz

* Create a class `MSDRadixSort` under [`edu.emory.mathcs.cs323.distribution`](../tree/master/src/main/java/edu/emory/mathcs/cs323/sort/distribution) extending [`BucketSort`](../tree/master/src/main/java/edu/emory/mathcs/cs323/sort/distribution/BucketSort.java).
* `MSDRadixSort` must sort the most significant digit first, the 2nd most significant digit next, and so on. Feel free to use the code in [`LSDRadixSort`](../tree/master/src/main/java/edu/emory/mathcs/cs323/sort/distribution/LSDRadixSort.java).
* Run the [unit test](../tree/master/src/test/java/edu/emory/mathcs/cs323/sort/SortTest.java) and make sure your sorting algorithms perform accurately.
* Compare the speed between `LSDRadixSort` and `MSDRadixSort` using the [unit test](../tree/master/src/test/java/edu/emory/mathcs/cs323/sort/SortTest.java). Write a report about the speed comparison and save it as `quiz3.pdf`.