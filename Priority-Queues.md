## Reading

* [Priority queue](https://en.wikipedia.org/wiki/Priority_queue).
* [Binary heap](https://en.wikipedia.org/wiki/Binary_heap).

## Exercise

* [Source codes](../tree/master/src/main/java/edu/emory/mathcs/cs323/queue).
* [Unit tests](../tree/master/src/test/java/edu/emory/mathcs/cs323/queue).

## Quiz

* Create a class `TernaryHeap` under [`edu.emory.mathcs.cs323.queue`](../tree/master/src/main/java/edu/emory/mathcs/cs323/queue) extending the abstract class [`AbstractPriorityQueue`](../tree/master/src/main/java/edu/emory/mathcs/cs323/queue/AbstractPriorityQueue.java).
* Each node in `TernaryHeap` must take at most 3 children instead of 2 (so it becomes a ternary instead of binary tree). Feel free to use the code in [`BinaryHeap`](../tree/master/src/main/java/edu/emory/mathcs/cs323/queue/BinaryHeap.java).
* Run the [unit test](../tree/master/src/test/java/edu/emory/mathcs/cs323/queue/PriorityQueueTest.java) and make sure your heap performs accurately.
* Compare the speed between `TernaryHeap` and `BinaryHeap` for both the `add` and `remove` operations using the [unit test](../tree/master/src/test/java/edu/emory/mathcs/cs323/queue/PriorityQueueTest.java). Write a report about the speed comparison and save it as `quiz1.pdf`.