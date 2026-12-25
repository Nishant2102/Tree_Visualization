# Trees in C

I wrote three versions of a tree and put them behind the same menu. Try inserting 10, 20 and 30 in order into the [binary search tree](binary_tree.c) and the [AVL tree](avl_tree.c). The first grows to the right. The second rotates so that 20 becomes the root.

The [B-tree](b_tree.c) stores multiple keys in a node. That's the main difference to look for when printing the tree.

## Build and run

```bash
git clone https://github.com/Nishant2102/Tree_Visualization.git
cd Tree_Visualization
gcc -std=c99 main.c -o trees -lm
./trees
```

Compile main.c alone. It includes the three implementation files directly. Choose 1 for AVL, 2 for a binary search tree or 3 for a B-tree.
