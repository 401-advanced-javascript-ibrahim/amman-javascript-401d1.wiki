# Linked Lists

## What is a Linked Lists?
- I is a sequence of Nodes that are connected to each other.

## Terminology:
- `Next` => refers to the next node.
- `Current` => refers to the type `Node` that is currently being looked at.
- `Head`: => refers to the first node in a linked list.
- There are **two** types of `Node`, ***Singly & Doubly***

## What does it look like
### Singly node: 
![](https://codefellows.github.io/common_curriculum/data_structures_and_algorithms/Code_401/class-05/resources/images/LinkedList1.PNG)

### Traversal:
- To traversing a linked list, your best way to do that through `while()` loop we'll not be able to use `for()` or `forEach`. The most helpful when traversing is `current` to know where you are.

### Adding a Node:
1. Set `Current` to equal `Head`
2. use `Add()`

### Print Out Nodes:
- go to `Head`
- Create a loop 
- before the loop ends set the `Current` to the next node.

### Prerequisites:
- When making your `Node` class, consider requiring a value to be passed in to require that each node has a value.

-When making a Linked List, you may want to require that at least one node gets passed in upon instantiation. This first node is what your `Head` and `Current` will point too.

