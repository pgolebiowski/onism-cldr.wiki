## Problem
Given a tree `T` and a list of patterns `P`, exclude all the subtrees according to the [patterns specification](Patterns). This, in fact, is writing `gitignore` for trees.

## Visualization
To understand the algorithm, it may be helpful to visualize the process of including/excluding certain parts of the tree.

#### Legend
  * Green rectangles represent patterns of `include` type.
  * Red rectangles represent patterns of `exclude` type.
  * Texts within rectangles represent the sets of nodes matched by JSON paths of those patterns (not shown).
  * Yellow circles mark nodes matched by the current pattern. The number inside is *point in time*.
  * Darker shades of green and red denote nodes whose statuses are updated in the decision dictionary.
  * Brighter shades of green and red denote nodes whose statuses are inferred.

<p align="center"><img src="https://raw.githubusercontent.com/wiki/pgolebiowski/onism-cldr/resources/subsetting-0.png" width= "60%"/></p>

---
<p align="center"><img src="https://raw.githubusercontent.com/wiki/pgolebiowski/onism-cldr/resources/subsetting-1.png" width= "60%"/></p>
---
<p align="center"><img src="https://raw.githubusercontent.com/wiki/pgolebiowski/onism-cldr/resources/subsetting-2.png" width= "60%"/></p>
---
<p align="center"><img src="https://raw.githubusercontent.com/wiki/pgolebiowski/onism-cldr/resources/subsetting-3.png" width= "60%"/></p>
---
<p align="center"><img src="https://raw.githubusercontent.com/wiki/pgolebiowski/onism-cldr/resources/subsetting-4.png" width= "60%"/></p>

## Algorithm

#### Part 1
Let `D` be a dictionary that remembers decisions (`include` or `exclude`) for nodes. This dictionary will be used later when traversing the tree `T` in post-order.

Iterate through the list of patterns, in sequence. For each pattern, we've got the following information:

  * Set of nodes `N` it matches,
  * Decision to be made (`include` or `exclude`) for subtrees specified by nodes in `N`.

Now, for the roots of those subtrees (so every node `n` within `N`), remember two pieces of information in the dictionary `D`:

  1. Decision (`include` or `exclude`),
  2. *Point in time* - index of the current pattern (so a number greater than for the previous pattern and lesser than for the next pattern).

#### Part 2
Once the list of patterns is processed, unwanted nodes can be excluded from the tree `T`. Note that although we don't have all the information for each node explicitly stored within `D`, we can infer it.

Traverse the `T` in post-order to remove unwanted nodes. Visiting a node `n`, if it has been explicitly assigned a decision `d` in `D` and this decision is **newer** (so more up-to-date) than the decision for the parent of `n`, then take `d`. Otherwise, inherit the decision from the parent. Note this decision inferring is a memory and performance optimization, because many nodes weren't processed and haven't had any decisions assigned in `D`.

Now the actual post-order action: if a node does not have any children and the decision is to exclude it - remove it from the parent. This will do a bottom-up cleanup on a tree.

## Analysis

#### Performance
Pessimistically, the set of nodes `N` matched by a pattern can contain all the nodes in `T`. In that case, the complexity of part 1 is `O(number of patterns * number of nodes in T)`. This is the same complexity we would get for a naive algorithm that processes the entire list of patterns for every single node in `T`, storing decisions explicitly.

However, this *worst* case occurs only when all the patterns match all the nodes **explicitly**. That doesn't make much sense. For example, if someone wants to exclude all the nodes under `main`, pattern `main.*` should be used, because it matches only the children of the `main` node. If those children are removed - their children will not be in T, obviously. Using `main..` would result in matching **all descendants explicitly**. Overkill.

In the optimistic case each pattern matches exactly one node. This is much closer to the reality and has the complexity `O(number of patterns * height of T)`.

Part 2 is simply a single post-order traversal, which has complexity `Θ(number of nodes in T)`.

#### Memory
Pessimistically, if all the nodes are matched explicitly by some patterns, the size of the decision dictionary will be `O(number of nodes in T)`, thus resulting in total memory consumption `O(2*(number of nodes in T) + number of patterns)`.

Optimistically (when each pattern matches one node), only one element is added/updated in the decision dictionary for each pattern. Thus, the complexity is `O(number of nodes in T + 2*(number of patterns))`.
