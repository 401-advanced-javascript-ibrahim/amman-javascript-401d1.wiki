# Trees

## Common Terminology

- _**Node**_ : A node is the individual item/data that makes up the data structure
- _**Root**_ : The root is the first/top Node in the tree
- _**Left Child**_ : The node that is positioned to the left of a root or node
- _**Right Child**_ : The node that is positioned to the right of a root or node
- _**Edge**_ : The edge in a tree is the link between a parent and child node
- _**Leaf**_ : A leaf is a node that does not contain any children
- _**Height**_ : The height of a tree is determined by the number of edges from the root to the bottommost node.


### Sample Tree
![](https://codefellows.github.io/common_curriculum/data_structures_and_algorithms/Code_401/class-15/resources/images/BinaryTree1.PNG)

## Traversals
- Depth First
- Breadth First

### Depth First:
- is where we prioritize going through the depth (height) of the tree first. Here are the methods for depth first:
  - Pre-order: `root >> left >> right`:
     - Pre-order means that the root has to be looked at first. In our case, looking at the root just means that we output its value.
  - In-order: `left >> root >> right`
  - Post-order: `left >> right >> root`

### Breadth First:
- It iterates through the tree by going through each level of the tree node-by-node.

## Binary Trees
- Trees can have any number of children per node, but Binary Trees restrict the number of children to two.

### Adding a node
- One strategy for adding a new node to a binary tree is to fill all “child” spots from the top down.

### Big O
- The Big O space complexity for a node insertion using breadth first insertion will be O(w), where w is the largest width of the tree. For example, in the above tree, w is 4.

## Binary Search Trees
- is a type of tree that does have some structure attached to it.

### Searching a BST
- Searching a BST can be done quickly, because all you do is compare the node you are searching for against the root of the tree or sub-tree.

### Big O
- The Big O space complexity of a BST search would be O(1). During a search, we are not allocating any additional space.

## [See it on wiki](https://github.com/401-advanced-javascript-ibrahim/amman-javascript-401d1/wiki/Trees)