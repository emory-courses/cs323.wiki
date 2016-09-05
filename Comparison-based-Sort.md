## Reading

* [Selection sort](https://en.wikipedia.org/wiki/Selection_sort).
* [Insertion sort](https://en.wikipedia.org/wiki/Insertion_sort).
* [Heap sort](https://en.wikipedia.org/wiki/Heapsort).
* [Shell sort](https://en.wikipedia.org/wiki/Shellsort).

## Exercise

* [Source codes](../tree/master/src/main/java/edu/emory/mathcs/cs323/sort/comparison)
* [Unit tests](../tree/master/src/test/java/edu/emory/mathcs/cs323/sort)

## Quiz

* Create a class `TernaryHeap` under `edu.emory.mathcs.cs323.queue`. This class must extend [`AbstractPriorityQueue`](../tree/master/src/main/java/edu/emory/mathcs/cs323/queue/AbstractPriorityQueue.java) and define all of the abstract methods.
* Each node in `TernaryHeap` must take 3 children instead of 2 (so it becomes a ternary instead of binary tree). Feel free to use the code in [`BinaryHeap`](../tree/master/src/main/java/edu/emory/mathcs/cs323/queue/BinaryHeap.java).
* Run the [unit test](../tree/master/src/test/java/edu/emory/mathcs/cs323/queue/PriorityQueueTest.java) and make sure your heap performs accurately.
* Compare the speed of `TernaryHeap` with `BinaryHeap` for both the `add` and `remove` operations using the [unit test](../tree/master/src/test/java/edu/emory/mathcs/cs323/queue/PriorityQueueTest.java). Write a report about the speed comparison and save it as `quiz1.pdf`.