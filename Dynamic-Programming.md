## Fibonacci Sequence

* Create a package [`cs323.dynamic.fibonacci`](https://github.com/jdchoi77/emory-courses/tree/master/src/main/java/edu/emory/mathcs/cs323/dynamic/fibonacci).
* Download the [`AbstractFibonacci`](https://github.com/jdchoi77/emory-courses/blob/master/src/main/java/edu/emory/mathcs/cs323/dynamic/fibonacci/AbstractFibonacci.java) class and put it under `fibonacci`.
* Create classes [`RFibonacci`](https://github.com/jdchoi77/emory-courses/blob/master/src/main/java/edu/emory/mathcs/cs323/dynamic/fibonacci/RFibonacci.java), [`LFibonacci`](https://github.com/jdchoi77/emory-courses/blob/master/src/main/java/edu/emory/mathcs/cs323/dynamic/fibonacci/LFibonacci.java), [`DFibonacci`](https://github.com/jdchoi77/emory-courses/blob/master/src/main/java/edu/emory/mathcs/cs323/dynamic/fibonacci/DFibonacci.java) under `fibonacci`.
 * Extend `AbstractFibonacci`.
* Override the `get2p` method under `RFibonacci`, `LFibonacci`, `DFibonacci` using recursion, dynamic programming, and a loop, respectively.
 * `@param k` must be greater than 1.
 * `@return` the `k`'th Fibonacci number.

## Tower of Hanoi

* Create a package [`cs323.dynamic.hanoi`](https://github.com/jdchoi77/emory-courses/tree/master/src/main/java/edu/emory/mathcs/cs323/dynamic/hanoi).
* Download the [`AbstractHanoi`](https://github.com/jdchoi77/emory-courses/blob/master/src/main/java/edu/emory/mathcs/cs323/dynamic/hanoi/AbstractHanoi.java) class and put it under `hanoi`.
* Create classes [`RHanoi`](https://github.com/jdchoi77/emory-courses/blob/master/src/main/java/edu/emory/mathcs/cs323/dynamic/hanoi/RHanoi.java) and [`DHanoi`](https://github.com/jdchoi77/emory-courses/blob/master/src/main/java/edu/emory/mathcs/cs323/dynamic/hanoi/DHanoi.java) under `hanoi`.
 * These classes extend `AbstractHanoi`.
* Override the `solve` method under `RHanoi` and `DHanoi` using recursion and dynamic programming, respectively.
 * `@param n` the total number of rings.
 * `@param source` the source tower.
 * `@param intermediate` the intermediate tower.
 * `@param destination` the destination tower.
 * `@return` a list of steps to move all rings from `source` to `destination`.

## Longest Common Subsequence

* Create a package [`cs323.dynamic.lcs`](https://github.com/jdchoi77/emory-courses/tree/master/src/main/java/edu/emory/mathcs/cs323/dynamic/lcs).
* Download the [`AbstractLCS`](https://github.com/jdchoi77/emory-courses/blob/master/src/main/java/edu/emory/mathcs/cs323/dynamic/lcs/AbstractLCS.java) class and put it under `lcs`.
* Create classes [`RLCS`](https://github.com/jdchoi77/emory-courses/blob/master/src/main/java/edu/emory/mathcs/cs323/dynamic/lcs/RLCS.java) and [`DLCS`](https://github.com/jdchoi77/emory-courses/blob/master/src/main/java/edu/emory/mathcs/cs323/dynamic/lcs/DLCS.java) under `lcs`.
 * These classes extend `AbstractLCS`.
* Override the `solve` method under `RLCS` and `DLCS` using recursion and dynamic programming, respectively.
 * `@param c` the first array of characters.
 * `@param d` the second array of characters.
 * `@param i` the index of `c` to be compared.
 * `@param j` the index of `d` to be compared.
 * `@return` a longest common sequence of the specific strings `c` and `d`.

## Knapsack Problem

* Create a package [`cs323.dynamic.knapsack`](https://github.com/jdchoi77/emory-courses/tree/master/src/main/java/edu/emory/mathcs/cs323/dynamic/knapsack).
* Download the [`AbstractKnapsack`](https://github.com/jdchoi77/emory-courses/blob/master/src/main/java/edu/emory/mathcs/cs323/dynamic/knapsack/AbstractKnapsack.java) class and put it under `lcs`.
* Create classes [`RKnapsack`](https://github.com/jdchoi77/emory-courses/blob/master/src/main/java/edu/emory/mathcs/cs323/dynamic/knapsack/RKnapsack.java) and [`DKnapsack`](https://github.com/jdchoi77/emory-courses/blob/master/src/main/java/edu/emory/mathcs/cs323/dynamic/knapsack/DKnapsack.java) under `knapsack`.
 * These classes extend `AbstractKnapsack`.
* Override the `solve` method under `RKnapsack` and `DKnapsack` using recursion and dynamic programming, respectively.
 * `@param items` items to be entered into the knapsack.
 * `@param maxWeight` the maximum weight that the knapsack can hold.
 * `@return` a list of items maximizing the total value given `items` and `maxWeight`.

## Quiz

* For each k, how many times are the following methods called recursively?
 * [`RHanoi#solve(List<String> int, char, char, char)`](https://github.com/jdchoi77/emory-courses/blob/master/src/main/java/edu/emory/mathcs/cs323/dynamic/hanoi/RHanoi.java).
 * [`DHanoi#solve(List<String>, int, char, char, char, Map<String,int[]>)`](https://github.com/jdchoi77/emory-courses/blob/master/src/main/java/edu/emory/mathcs/cs323/dynamic/hanoi/DHanoi.java).
* Is there any clear pattern between k and the number of the method calls in each class?  Explain the pattern if there is one.
