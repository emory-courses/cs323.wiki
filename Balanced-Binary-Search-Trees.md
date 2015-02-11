## Balanced Binary Search Tree

* Create a package [`cs323.tree.balanced`](../tree/master/src/main/java/edu/emory/mathcs/cs323/tree/balanced).
* Create a class [`AbstractBalancedBinarySearchTree`](../tree/master/src/main/java/edu/emory/mathcs/cs323/tree/balanced/AbstractBalancedBinarySearchTree.java) under the `balanced` package.
* Declare an abstract method `balance`.
 * `@param node` the node to be balanced.
* Override the `add` and `remove` methods.
 * `@param key` the key of the node to be added and removed.
 * Call the `balance` method to keep the tree in balance.
* Define methods `rotateLeft` and `rotateRight`.
 * `@param node` the node to be rotated.
 * Rotate the specific node to left and right.

## AVL Node

* Create a class [`AVLNode`](../tree/master/src/main/java/edu/emory/mathcs/cs323/tree/balanced/AVLNode.java) under the `balanced` package.
 * Inherit the `AbstractBinaryNode` class and set `AVLNode` as the node type.
 * Make a generic type `T extends`[`Comparable<T>`](http://docs.oracle.com/javase/8/docs/api/java/lang/Comparable.html).
 * `int i_height` the height of this node.
* Create a constructor.
 * `@param key` the key of this node.
 * Intialize `i_height` to `1`.
* Define a method `getBalanceFactor`.
 * `@return` height(left-subtree) - height(right-subtree).
* Define a method `resetHeights`.
 * Reset the heights of this node and its ancestors, recursively.
* Override the `setLeftChild` and `setRightChild` methods.
 * `@param node` the child node.
 * Call the `resetHeights` method to update the heights.

## AVL Tree

* Create a class [`AVLTree`](../tree/master/src/main/java/edu/emory/mathcs/cs323/tree/balanced/AVLTree.java) under the `balanced` package.
 * Inherit the `AbstractBalancedBinarySearchTree` class and set `AVLNode` as the node type.
 * Make a generic type `T extends`[`Comparable<T>`](http://docs.oracle.com/javase/8/docs/api/java/lang/Comparable.html).
* Override the `createNode` method.
  * `@return` a [`AVLNode`](../tree/master/src/main/java/edu/emory/mathcs/cs323/tree/balanced/AVLNode.java) with the specific key.
* Override the `rotateLeft` and `rotateRight` methods.
 * `@param node` the node to be rotated.
 * Call the `node.resetHeights` method to update the heights.
* Override the `balance` method.
 * `@param node` the node to be balanced.
 * Read [AVL tree](http://en.wikipedia.org/wiki/AVL_tree).

## Red-Black Node

* Create a class [`RedBlackNode`](../tree/master/src/main/java/edu/emory/mathcs/cs323/tree/balanced/RedBlackNode.java) under the `balanced` package.
 * Inherit `AbstractBinaryNode` and set `RedBlackNode` as the node type.
 * Make a generic type `T extends`[`Comparable<T>`](http://docs.oracle.com/javase/8/docs/api/java/lang/Comparable.html).
 * `boolean b_red` `true` if this node is red; otherwise, `false`.
* Create a constructor.
 * `@param key` the key of this node.
 * Intialize `b_red` to `true`.
* Define methods `isRed` and `isBlack`.
 * `@return` `true` if this node is red and black.
* Define methods `setToRed` and `setToBlack`.
 * Set this node to red and black.

## Red-Black Tree

* Create a class [`RedBlackTree`](../tree/master/src/main/java/edu/emory/mathcs/cs323/tree/balanced/RedBlackTree.java) under the `balanced` package.
 * Inherit `AbstractBalancedBinarySearchTree` and set `RedBlackNode` as the node type.
 * Make a generic type `T extends`[`Comparable<T>`](http://docs.oracle.com/javase/8/docs/api/java/lang/Comparable.html).
* Override the `createNode` method.
  * `@return` a [`RedBlackNode`](../tree/master/src/main/java/edu/emory/mathcs/cs323/tree/balanced/RedBlackNode.java) with the specific key.
* Override the `balance` method.
 * `@param node` the node to be balanced.
 * Read [Red-Black tree](http://en.wikipedia.org/wiki/Red–black_tree).

## Quiz

* Explain how the `remove` method works in [`AbstractBalancedBinarySearchTree`](../tree/master/src/main/java/edu/emory/mathcs/cs323/tree/balanced/AbstractBalancedBinarySearchTree.java).
 * Explain what gets assigned to “lowest” in line 43.
 * Explain how the `balance` method in [`AVLTree`](../tree/master/src/main/java/edu/emory/mathcs/cs323/tree/balanced/AVLTree.java) and [`RedBlackTree`](../tree/master/src/main/java/edu/emory/mathcs/cs323/tree/balanced/RedBlackTree.java) keeps the tree in balance (or not in balance) after a removal.