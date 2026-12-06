---
layout: default
title: Lab 5
nav_order: 6
---

# CSCI 3212 Lab 5: AVL Tree Deletion and Rebalancing

In this lab, you will extend your AVL tree implementation from Lab 4 by implementing
deletion with post-deletion rebalancing. You will trace and implement AVL deletion,
analyze why deletions require more complex rebalancing than insertions, and
empirically compare insertion and deletion cost.

This lab reuses the pointer-based linked AVL trees and rotation infrastructure
from Lab 4. Deletion follows the same three BST deletion cases (0, 1, 2 children),
then rebalances every ancestor of the deleted node on the way up toward the root.
Unlike insertion, a single deletion can trigger **multiple independent rotations**
at different ancestors.

## Files and deliverables

| File | Your work |
|---|---|
| `README.md` | Complete the trace tables and written responses in your lab notes or a copy of this file |
| `avl_practice.py` | Implement `avl_delete` and complete the rebalancing loop; rotation functions from Lab 4 are provided |
| `lab_checks.py` | Provided checks and profiling demonstration; do not edit |

- [ ] Part 1: AVL deletion strategy, rebalancing pass conceptual understanding
- [ ] Part 2: Deletion traces (single rotation, double rotation, multiple rotations)
- [ ] Part 3: Implement `avl_delete` with post-deletion rebalancing
- [ ] Part 4: Analyze and compare insertion vs. deletion cost
- [ ] Run the practice file and resolve all failed checks.

Keep the function names and parameters unchanged. The provided checks inspect
pointer identities, in-order traversals, parent references, node heights, and
balance factors directly.

---

## Part 1: AVL Deletion Strategy

### Why deletion is harder than insertion

In Lab 4, AVL insertion was structured as: **insert → walk ancestors up → fix at most one violation**.
A single insertion creates a single "problem zone" (the inserted key's ancestors),
and one rotation fixes the entire subtree.

AVL deletion is fundamentally different:

1. **Multiple violation zones:** Deleting a node can cause imbalances at multiple
   ancestors simultaneously.
2. **Cascading rebalancing:** After fixing an imbalance at ancestor $z$ with a rotation,
   the rotated subtree may have a different height than before. This can cause a new
   imbalance higher up.
3. **Propagate further:** Unlike insertion (which stops after one rotation), deletion
   must check every ancestor all the way to the root. After each rotation, the
   rebalancing loop continues.

**Key insight:** An insertion at height $h$ changes the subtree's height by at most 1
locally, stopping rebalancing immediately. A deletion can propagate height changes
all the way to the root.

### Post-deletion rebalancing strategy

```text
AVL-DELETE(T, key)
  z = BST-DELETE(T, key)          // Perform BST deletion; z is the deleted node (or None)
  current = parent_of_deleted     // Start rebalancing from the parent of the deleted node
  while current != None
    UPDATE-HEIGHT(current)        // Recompute height after structural change
    bf = BALANCE-FACTOR(current)
    if |bf| >= 2                  // Imbalance detected
      // Determine which case (LL, RR, LR, RL) and rotate
      // Unlike insertion, the key is NOT available—use bf signs instead
      if bf > 1                   // Left-heavy
        if BALANCE-FACTOR(current.left) >= 0
          ROTATE-RIGHT(T, current)          // LL
          current = current.parent          // Move up after rotation
        else
          ROTATE-LEFT-RIGHT(T, current)     // LR
          current = current.parent          // Move up after rotation
      else if bf < -1             // Right-heavy
        if BALANCE-FACTOR(current.right) <= 0
          ROTATE-LEFT(T, current)           // RR
          current = current.parent          // Move up after rotation
        else
          ROTATE-RIGHT-LEFT(T, current)     // RL
          current = current.parent          // Move up after rotation
    current = current.parent      // Continue to next ancestor
  return z
```

**Critical difference from insertion:** After a rotation in insertion, the rebalancing
stops immediately. In deletion, we must continue up the tree. The rotated subtree may
have a different height, creating imbalances higher up.

### 1.1 Short answer: BST deletion reminder

**TODO 1.1:** Briefly recall the three deletion cases from Lab 3/4:
- What happens when the target node has 0 children? Its parent’s pointer to it become NONE
- What happens when the target node has 1 child? Replace the deleted node with its only child
- What happens when the target node has 2 children, and why is the in-order successor used? Find the in order successor which is the
smallest node in the right subtree. We do this to preserve BST ordering

### 1.2 Short answer: Height change after deletion

**TODO 1.2:** When you delete a leaf node from an AVL tree:
- Does the leaf's parent's height change? By how much? It can decrease by 1 if that deleted leaf determined its height
- Can the grandparent's height change? Yes
- Can the imbalance propagate to the root? Yes. The height decrease can continue from one ancestor to the next to the root 

---

## Part 2: AVL Deletion Traces

### Example: AVL trees for deletion traces

For the traces below, we use AVL trees built carefully so that deletions trigger imbalances.

### 2.1 Trace: Single rotation after deletion

Start with this AVL tree:
```
      30
     /  \
   20    40
   /
  10
```
(All nodes balanced: 30 has BF=1, 20 has BF=1, others BF=0.)

**TODO 2.1:** Delete key `40` from this tree. Trace the rebalancing:

1. Perform BST deletion of 40 (it's a leaf). What is the tree after deletion?

   30 is the root, 20 is its left child, and 10 is the left child of 20.

2. Rebalance from the parent of the deleted node (30).

   Update the height and balance factor of 30.

3. What is the balance factor at 30?

   BF = +2

4. Identify the violation signature (LL, RR, LR, or RL) and the required rotation.

   LL, right rotate 30.

5. After rotation, is the tree still imbalanced? If so, continue rebalancing.

   No, all nodes are balanced.

6. Draw the final tree and record the in-order traversal.

   ```
       20
      /  \
    10    30
   ```

   In-order traversal: [10, 20, 30]

| Step | Action | Tree state | Unbalanced node | BF | Signature | Rotation | Notes |
|---|---|---|---|---|---|---|---|
| 1 | Delete 40 | 40 is removed (leaf) | - | - | - | - | Tree now has 30 root, 20 left, nothing right |
| 2 | Rebalance from 30 | 30 is left heavy | 30 | +2 | LL | Right rotate 30 | Left child 20 is also left heavy |
| 3 | After rotation | 20 becomes root, with 10 left and 30 right | none | 0 | - | - | Final state |

### 2.2 Trace: Double rotation after deletion

Start with this AVL tree:
```
      30
     /  \
   10    40
    \
    20
```
(All nodes balanced: 30 has BF=0, 10 has BF=-1, others BF=0.)

**TODO 2.2:** Delete key `40` from this tree. Trace the rebalancing:

1. Perform BST deletion of 40 (it's a leaf).

   Remove 40 from the right side of 30.

2. Rebalance from the parent of the deleted node (30).

   Update the height and balance factor of 30.

3. What is the balance factor at 30 after 40 is deleted?

   BF = +2

4. Identify the violation signature. Is node 10 left-heavy or right-heavy?

   LR violation. Node 10 is right-heavy with BF = -1.

5. Which rotation(s) are needed (single or double)?

   Double rotation: left rotate 10, then right rotate 30.

6. Draw the final tree and record the in-order traversal.

   ```
       20
      /  \
    10    30
   ```

   In-order traversal: [10, 20, 30]

| Step | Action | Current node | BF before | Signature | Rotation applied | BF after |
|---|---|---|---|---|---|---|
| 1 | Delete 40 | 30 | +2 | LR | Left rotate 10, then right rotate 30 | 0 |
| 2 | Verify final | 20 | 0 | None | None | 0 |

### 2.3 Trace: Two-child deletion with rebalancing

Start with this AVL tree:
```
        50
       /  \
      30   70
     / \     \
   20  40    80
   /
  10
```
(All balanced initially.)

**TODO 2.3:** Delete key `30`. This is a 2-child deletion (has both 20 and 40 as children).
Trace the rebalancing:

1. Find the in-order successor of 30 (minimum of right subtree: 40).
2. Perform the transplant: replace 30 with 40, move 40's children appropriately.
3. Rebalance from the appropriate starting node (the parent of where 40 was removed).
4. At each step, identify any violation and apply the necessary rotation.
5. Continue until no more imbalances exist.

| Step | Current node | BF | Imbalanced? | Violation | Rotation applied |
|---|---|---|---|---|---|
| 1 | 40 (after replacing 30 with 40) | +2 | Yes | LL | Right rotate 40 |
| 2 | 50 | 0 | No | None | None |

Tree after replacing 30 with its in-order successor, 40:

```
        50
       /  \
      40   70
     /       \
    20        80
   /
  10
```

Node 40 has a balance factor of +2, and its left child 20 has a balance factor of +1. This is an LL violation, so a right rotation is performed at 40.

Final tree:

```
        50
       /  \
      20   70
     /  \    \
    10  40    80
```

Node 50 has a balance factor of 0, so no additional rotations are needed.

In-order traversal: [10, 20, 40, 50, 70, 80]

---

## Part 3: Implementation

Open `avl_practice.py` and implement the deletion function:

### 3.1 Implement AVL deletion

**TODO 3.1:** Complete `avl_delete(tree, key)` in `avl_practice.py`.

The skeleton is provided. Complete the rebalancing loop to:
1. Identify the parent of the deleted node to start rebalancing from.
2. Walk up from that node to the root, checking and fixing each ancestor.
3. Return the deleted node (or `None` if key not found).

Your implementation must:
- Correctly identify the rebalancing start point for all three BST deletion cases.
- Update heights and balance factors as you walk up.
- Recognize and apply the correct rotation for each violation signature (LL, RR, LR, RL).
- **Continue rebalancing at every ancestor** (unlike insertion, which stops after one rotation).

Provided helpers (already implemented):
- `transplant(tree, u, v)` - updates tree pointers
- `tree_minimum(node)` - finds minimum in subtree
- `tree_search(node, key)` - searches for key
- `balance_factor(node)` - returns BF
- `rotate_left(tree, node)`, `rotate_right(tree, node)` - single rotations
- `rotate_left_right(tree, node)`, `rotate_right_left(tree, node)` - double rotations
- `update_height(node)` - recalculates node's height

```bash
python3 avl_practice.py
```

---

## Part 4: Insertion vs. Deletion Comparison

Once deletion is working, the test suite runs a profiling experiment:
insert and delete 1000 random keys into an AVL tree,
measuring the number of rotations triggered by each operation.

### 4.1 Short answer: Why is deletion costlier?

**TODO 4.1:** Based on your implementation and understanding of the algorithm:

1. Why can a single deletion trigger multiple rotations at different ancestors,
   whereas a single insertion triggers at most one rotation?  Deletion can reduce the height of a subtree. This height decrease can make multiple ancestors unbalanced, so the algorithm may need to perform rotations at several levels. Insertion can also require a double rotation, but fixing the first unbalanced ancestor restores that subtree to its previous height, so no higher ancestor becomes newly unbalanced.
2. What property of rotations ensures that insertion stops after one fix? After rebalancing an insertion, the rotated subtree returns to its original height before the insertion. This means the height change does not propagate any further up the tree.
3. Does a deletion ever need to rebalance higher than the root? Explain. No. The algorithm starts at the affected node's parent and continues toward the root, checking each ancestor. The root is the highest node that can require rebalancing.

### 4.2 Short answer: Real-world implications

**TODO 4.2:** Consider a scenario where an application frequently insertions and deletions
in an AVL tree (e.g., a priority queue or cache).

1. Based on the rotation cost, would you expect insertions or deletions to be slower? Deletions can be slower because they may require multiple rotations at different ancestors, whereas insertion needs at most one rebalancing fix.
2. If deletions become a bottleneck, what alternative data structure (from this course)
   might handle deletions more efficiently? A red-black tree

---

## Final check

Run the practice file from within the `lab5/` directory:

```bash
python3 avl_practice.py
```

- Any unfinished function reports `[TODO]`.
- Any logic error or failed assertion reports `[FAIL]`.
- Any fully working function reports `[PASS]`.

The practice file exits with a nonzero exit code if any check is unfinished or
failing. When all checks pass, the command returns exit code `0`.

The profiling output compares insertion vs. deletion rotation counts on random keys
and provides empirical evidence of why deletion is costlier.
