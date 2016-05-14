# Subsetting

### Problem
Given a tree `T` and a list of patterns `P`, exclude all the subtrees according to the behavior specified in [Patterns](Patterns).

### Algorithm

#### Part 1
Let `D` be a dictionary that remembers decisions (`include` or `exclude`) for nodes. This dictionary will be used later when traversing the tree `T` in post-order.

Iterate through the list of patterns, in order. For each pattern, we've got the following information:

  * Set of nodes `N` it matches,
  * Decision to be made (`include` or `exclude`) for subtrees represented by nodes `N` (rooted at them).

Now for the roots of those subtrees (so every node `n` within `N`) remember two pieces of information:

  1. Decision (`include` or `exclude`),
  2. Point in time `t` (equal for all nodes in `N` but later than for the previous pattern and earlier than for the next pattern).

#### Part 2
Once the list of patterns is processed, unwanted nodes can be excluded from the tree `T`. Note that although we don't have all the information for each node explicitly stored within `D`, we can infer it.

Traverse the `T` in post-order to remove unwanted nodes. Visiting a node `n`, if it has been explicitly assigned a decision `d` in `D` and this decision is **newer** than the decision for the parent of `n`, then take `d`. Otherwise, inherit the decision from the parent. Note this decision inferring is a memory and performance optimization, because many nodes weren't processed and haven't had any decisions assigned in `D`.

Now the actual post-order action: if a node does not have any children and the decision is to exclude it - remove it from the parent. This will do a bottom-up cleanup on a tree.
