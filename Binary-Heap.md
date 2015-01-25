## Abstract Priority Queue

* Create a package [`cs323.queue`](../tree/master/src/main/java/edu/emory/mathcs/cs323/queue).
* Create an abstract class [`AbstractPriorityQueue`](../tree/master/src/main/java/edu/emory/mathcs/cs323/queue/AbstractPriorityQueue.java) under `queue`.
 * Make a generic type `T extends Comparable<T>`].
* Declare an abstract method `add`.
 * `@param key` a comparable key to be added.
* Declare an abstract method `removeMax`.
 * `@return` the key with the highest priority.
 * `@throws`[`NoSuchElementException`]
(http://docs.oracle.com/javase/8/docs/api/java/util/NoSuchElementException.html) if the queue is empty.
* Declare an abstract method `size`.
 * `@return` the number of keys in this queue.
* Define an abstract method `isEmpty`.
 * `@return` true if the queue is empty; otherwise, false.

## Binary Heap

* Create a class [`BinaryHeap`](../tree/master/src/main/java/edu/emory/mathcs/cs323/queue/BinaryHeap.java) under the `queue` package.
 * Extend the `AbstractPriorityQueue` class.
 * `List<T> l_keys` - contains all keys, including a dummy key at the front.
 * `int n_size` - counts the number of keys in the heap.
* Override the `add` method.
 * Add the key to the end of `l_keys`, and increase `n_size` by 1.
 * Perform [`swim`](http://algs4.cs.princeton.edu/24pq/) (bottom-up reheapify).
* Override the `removeMax` method.
 * Swap the last and the first keys in `l_keys`.
 * Remove and keep the last key in `l_keys`; decrease `n_size` by 1.
 * Perform [`sink`](http://algs4.cs.princeton.edu/24pq/) (top-down reheapify).
* Override the `size` method.
 * `@return` `n_size`.

## Accuracy Test

* Create a list of random comparable keys.
* Add all keys in the list to a priority queue.
* Test if the `removeMax` method in [`EagerPriorityQueue`](https://github.com/jdchoi77/emory-courses/blob/master/src/main/java/edu/emory/mathcs/cs323/queue/EagerPriorityQueue.java) and [`BinaryHeap`](https://github.com/jdchoi77/emory-courses/blob/master/src/main/java/edu/emory/mathcs/cs323/queue/BinaryHeap.java):
 * Returns the correct key.
 * Throws the [No Such Element Exception](http://docs.oracle.com/javase/8/docs/api/java/util/NoSuchElementException.html) if the queue is empty.
* [`PriorityQueueTest#testAccuracy()`](https://github.com/jdchoi77/emory-courses/blob/master/src/test/java/edu/emory/mathcs/cs323/queue/PriorityQueueTest.java).

## Speed Comparison

* Create lists of 100, 200, ..., 1000 random comparable keys.
* For each algorithm,
 * Measure the time it takes to `add` and `removeMax` all keys in each list.
 * Repeat this procedure 1K times, and sum the times for each algorithm.
* [`PriorityQueueTest#testSpeed()`](https://github.com/jdchoi77/emory-courses/blob/master/src/test/java/edu/emory/mathcs/cs323/queue/PriorityQueueTest.java).

## Extra Credit

* Create a class `HeapSelect` under the `select` package.
 * The class extends the `AbstractSelect` class.
* Define the `select` method.
 * Use [`BinaryHeap`](https://github.com/jdchoi77/emory-courses/blob/master/src/main/java/edu/emory/mathcs/cs323/queue/BinaryHeap.java) for finding the k'th maximum key.
* Compare the speeds between [`SmartSelect`](https://github.com/jdchoi77/emory-courses/blob/master/src/main/java/edu/emory/mathcs/cs323/select/SmartSelect.java) and `HeapSelect` using [`SelectTest#testSpeed()`](https://github.com/jdchoi77/emory-courses/blob/master/src/test/java/edu/emory/mathcs/cs323/select/SelectTest.java).