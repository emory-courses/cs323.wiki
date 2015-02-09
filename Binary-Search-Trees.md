## Binary Node

* Create a package [`cs323.tree`](../tree/master/src/main/java/edu/emory/mathcs/cs323/tree).
* Download the [`AbstractBinaryNode`](../tree/master/src/main/java/edu/emory/mathcs/cs323/tree/AbstractBinaryNode.java) class and put it under the `tree` package.
* Create a class [`BinaryNode`](../tree/master/src/main/java/edu/emory/mathcs/cs323/tree/BinaryNode.java) under the `tree` package.
 * Inherit the `AbstractBinaryNode` class.
 * Make a generic type `T extends`[`Comparable<T>`](http://docs.oracle.com/javase/8/docs/api/java/lang/Comparable.html).
* Define a constructor.
 * `@param key` the key of this node.

## Binary Search Tree

* Download the [`AbstractBinarySearchTree`](../tree/master/src/main/java/edu/emory/mathcs/cs323/tree/AbstractBinarySearchTree.java) class and put it under the `tree` package.
* Create a class [`BinarySearchTree`](../tree/master/src/main/java/edu/emory/mathcs/cs323/tree/BinarySearchTree.java) under the `tree` package.
 * Inherit the `AbstractBinarySearchTree` class.
 * Make a generic type `T extends`[`Comparable<T>`](http://docs.oracle.com/javase/8/docs/api/java/lang/Comparable.html).
* Override the `createNode` method.
  * `@param key` the key of this node.
  * `@return` a [`BinaryNode`](../tree/master/src/main/java/edu/emory/mathcs/cs323/tree/BinaryNode.java) with the specific key.
