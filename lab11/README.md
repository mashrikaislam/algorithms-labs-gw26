---
layout: default
title: Lab 11
nav_order: 12
---

# CSCI 3212 Lab 11: Dynamic Programming and Maximum Flow

Dynamic programming saves answers to smaller problems so we can reuse them.
This week, we will build tables for two problems, then work backward through
those tables to recover the choices that produced an optimal answer. We will
also cover maximum flow from the November 12 lecture.

1. **Part 1: 0/1 Knapsack:** Choose items that give the highest value within a weight limit.
2. **Part 2: Longest Common Subsequence:** Find a longest sequence shared by two strings.
3. **Part 3: Maximum Flow:** Send as much as possible through a network of limited edges.

## Files and deliverables

| File | Your work |
|---|---|
| `README.md` | Short traces and analysis questions |
| `dynamic_programming.py` | Four implementation TODOs (Parts 1 and 2) |
| `network_flow.py` | One implementation TODO (Part 3) |
| `lab_checks.py` | Provided checks |

- [ ] Build the knapsack table and recover the selected items.
- [ ] Build the LCS table and recover a common subsequence.
- [ ] Find a maximum flow and the matching minimum cut.

### From recursion to a table

A recursive solution can ask the same question many times. For example,
computing `F(5)` and `F(4)` recursively both requires `F(3)`.
**Memoization** saves a recursive call's answer for later calls.
**Tabulation** fills answers in an order that makes each dependency available
before it is needed. We will use tabulation here.

For each problem, identify the **state** (what one cell means), the
**recurrence** (how smaller answers produce it), the **base cases**, and
the **fill order**. The optimization problems below have optimal substructure:
once we fix a choice, we can use an optimal answer to the smaller problem
that remains. Their subproblems also overlap, so saving those answers helps.

---

## Part 1: 0/1 Knapsack

### Background: Take it or leave it

Each item has a weight and a value. Choose a subset whose total weight is
at most capacity `W`, maximizing total value. Each item can be used once.
Items with identical weights and values are still separate items.

The lecture example has capacity `10`:

| Item | Weight | Value |
|---|---|---|
| 1 | 6 | 30 |
| 2 | 5 | 20 |
| 3 | 5 | 20 |

Choosing the highest value-to-weight ratio first takes item 1 and leaves
four units of unused capacity. A DP table lets us compare all valid
combinations without listing every subset.

Define `dp[i][w]` as the best value using the **first `i` items** with a
capacity limit of `w`. Row zero and column zero contain zero: having no
items or no capacity gives no value.

For item `i`, we can skip it and keep `dp[i-1][w]`. If it fits, we can take
it and add its value to `dp[i-1][w-weight]`. Both choices use the previous
row, which keeps us from taking the same item again.

In Python, item `i` is at index `i-1`. Thus `weights[i-1]` and
`values[i-1]` describe the item considered in row `i`.

### Pseudocode: Build the table

```text
KNAPSACK-TABLE(weights, values, W)
  n = number of items
  dp = (n+1) by (W+1) table of zeros
  for i = 1 to n
    weight = weights[i-1]
    value = values[i-1]
    for w = 1 to W
      dp[i][w] = dp[i-1][w]
      if weight <= w
        dp[i][w] = max(dp[i][w], value + dp[i-1][w-weight])
  return dp
```

For example, `dp[2][6]` compares skipping item 2 (value 30) with taking
it (`20 + dp[1][1] = 20`). The cell stays 30.

### 1.1 Short trace

**TODO 1.1:** Use the lecture example. For each cell, show the value for
skipping the item, the value for taking it, and the resulting cell value.

| Cell | Skip | Take | Result |
|---|---|---|---|
| `dp[2][5]` | 0 | 20 + 0 = 20 | 20 |
| `dp[2][10]` | 30 | 20 + 0 = 20 | 30 |
| `dp[3][10]` | 30 | 20 + 20 = 40 | 40 |

Which items produce the final answer? Give their total weight and value.

**TODO**

### Recover the selected items

Start at `dp[n][W]`. If the value equals the cell directly above it, skip
that item. Otherwise, record the item and subtract its weight from the
remaining capacity. Move up one row either way. On a tie, we always skip
the current item so the result is predictable.

```text
KNAPSACK-ITEMS(dp, weights, W)
  chosen = empty list
  w = W
  for i = number of items down to 1
    if dp[i][w] != dp[i-1][w]
      append i-1 to chosen
      w = w - weights[i-1]
  reverse chosen
  return chosen
```

### 1.2 Implementation and analysis

**TODO 1.2A:** Complete `knapsack_table`. Assume positive integer weights,
nonnegative integer values, equal list lengths, and an integer capacity
`W >= 0`. Return the whole table, including its base row and column.

**TODO 1.2B:** Complete `knapsack_items`. It receives the completed table
and returns the selected **zero-based item indices** in increasing order.
Keep all inputs unchanged.

**TODO 1.3:** Answer each question.

1.  Derive the time and space bounds for building the table in terms of `n`
    and `W`. Give the traceback time separately.

    The table has (n+1)(W+1) cells, and each cell takes constant time to compute. So, the time and space complexity are both O(nW) for positive n and W. Traceback takes O(n) time because it visits each item at most once.

2.  A positive capacity stored in `b` binary bits can be as large as
    `2^b - 1`. Why is the table algorithm called *pseudo-polynomial*? What
    happens to its number of columns as `b` grows?

   The algorithm is pseudo-polynomial because its running time depends on the numerical value of W rather than the number of bits needed to represent W. With b bits, W can be as large as 2^b - 1, so the number of columns can grow exponentially with b.

3.  Memoization would instead start at `dp[n][W]` and save only the cells
    that the recursion reaches. Give one advantage of each approach.

    Memoization can save time and space by computing only the subproblems that are needed. Tabulation avoids recursive call overhead and computes the cells in a predictable order.

---

## Part 2: Longest Common Subsequence

### Background: Keep the order

A subsequence keeps characters in their original order and may skip
characters. For example, `AC` is a subsequence of `ABC`. A longest common
subsequence (LCS) is a longest sequence that appears in both input strings.
There can be several valid answers of the same length.

Define `c[i][j]` as the LCS length for the first `i` characters of `x` and
the first `j` characters of `y`. Empty prefixes give a base row and column
of zeros.

If `x[i-1] == y[j-1]`, extend the answer for the two shorter prefixes:
`c[i][j] = c[i-1][j-1] + 1`. Otherwise, compare dropping the last character
of either prefix: `max(c[i-1][j], c[i][j-1])`.

Fill rows from top to bottom, and each row from left to right. The cells
above, left, and diagonally above-left are then ready when needed.

### Pseudocode

```text
LCS-TABLE(x, y)
  c = (length(x)+1) by (length(y)+1) table of zeros
  for i = 1 to length(x)
    for j = 1 to length(y)
      if x[i-1] = y[j-1]
        c[i][j] = c[i-1][j-1] + 1
      else
        c[i][j] = max(c[i-1][j], c[i][j-1])
  return c

LCS-SEQUENCE(c, x, y)
  i = length(x), j = length(y)
  letters = empty list
  while i > 0 and j > 0
    if x[i-1] = y[j-1]
      append x[i-1] to letters
      i = i-1, j = j-1
    else if c[i-1][j] >= c[i][j-1]
      i = i-1
    else
      j = j-1
  reverse letters
  return letters joined into a string
```

Traceback starts at the bottom-right cell. Matching characters contribute
to the answer and move us diagonally. At a mismatch, follow the larger
neighbor; on a tie, move **up**. Characters are collected backward, so
reverse them before joining.

### 2.1 Short trace

Use the lecture's `x = "ABCB"` and `y = "BDCAB"`. The completed table is
provided so you can focus on the traceback.

| Prefix of `x` | Empty | B | BD | BDC | BDCA | BDCAB |
|---|---|---|---|---|---|---|
| Empty | 0 | 0 | 0 | 0 | 0 | 0 |
| A | 0 | 0 | 0 | 0 | 1 | 1 |
| AB | 0 | 1 | 1 | 1 | 1 | 2 |
| ABC | 0 | 1 | 1 | 2 | 2 | 2 |
| ABCB | 0 | 1 | 1 | 2 | 2 | 3 |

**TODO 2.1:** Starting at `(4, 5)`, list each visited `(i, j)`, the move
made, and any character recorded. Stop when either index reaches zero.
Give the final subsequence. Explain the move from `(3, 4)` using the two
neighboring values.

| Cell (i, j) | Move | Character recorded |
|---|---|---|
| (4, 5) | Diagonal to (3, 4) | B |
| (3, 4) | Left to (3, 3) | None |
| (3, 3) | Diagonal to (2, 2) | C |
| (2, 2) | Left to (2, 1) | None |
| (2, 1) | Diagonal to (1, 0) | B |

The traceback stops at (1, 0) because j = 0.

The final subsequence is "BCB", with a length of 3.

At (3, 4), the characters C and A do not match. The cell above, c[2][4], has a value of 1, while the cell to the left, c[3][3], has a value of 2. Therefore, we move left because 2 > 1.

### 2.2 Implementation and analysis

**TODO 2.2A:** Complete `lcs_table`, returning the full length table.

**TODO 2.2B:** Complete `lcs_sequence`, returning one LCS string using the
specified tie rule. It receives the table returned by `lcs_table`.
Empty input strings are valid and have an empty LCS. Keep inputs unchanged.

**TODO 2.3:** Answer each question.

1.  For strings of lengths `m` and `n`, derive the table's time and space
    bounds and the traceback time.

    The table contains (m+1)(n+1) cells, and each cell takes constant time to compute. Therefore, the time and space complexity are both O(mn) for nonempty strings. Traceback takes O(m+n) time because each move decreases at least one of the two indices.

2.  If we only needed the length, which rows would we need to keep while
    computing a new row?

    We only need to keep the previous row and the current row because each cell depends on the cell above, the cell to the left, and the cell diagonally above-left. This reduces the space complexity to O(n).

---

## Part 3: Maximum Flow

### Background: Push flow, then allow undo

A flow network is a directed graph with a **source** `s`, a **sink** `t`,
and a nonnegative capacity on each edge. A flow sends some amount along each
edge, never more than its capacity. Every vertex except `s` and `t` must
pass on exactly what it receives. We want the largest total flow from `s`
to `t`.

The **residual graph** shows what we can still change. If edge `u -> v` has
capacity `c` and carries flow `f`, it has `c - f` left going forward. It
also gets a backward edge `v -> u` with capacity `f`, which lets a later
path cancel flow that an earlier path sent.

An **augmenting path** goes from `s` to `t` using only residual edges with
positive capacity. Its **bottleneck** is the smallest of those capacities.
Ford–Fulkerson keeps finding such a path and pushing its bottleneck.
**Edmonds–Karp** finds each path with BFS, so every path it uses has the
fewest possible edges.

A **cut** splits the vertices into `S`, which contains `s`, and `T`, which
contains `t`. Its capacity adds the capacities of edges from `S` to `T`
only. Every flow is at most every cut's capacity. The
**max-flow min-cut theorem** says the largest flow equals the smallest cut.
When BFS can no longer reach `t`, the vertices it did reach form a smallest
cut.

### Pseudocode

The code stores capacities in an `n` by `n` matrix: `capacity[u][v]` is the
capacity of `u -> v`, and 0 means no edge. The provided `bfs_path` checks
neighbors in increasing index order. It returns a `parent` list when it
reaches `t`, or `None` otherwise.

```text
EDMONDS-KARP(capacity, s, t)
  residual = copy of capacity
  total = 0
  parent = BFS-PATH(residual, s, t)
  while parent is not None
    path = edges found by following parent from t back to s
    b = smallest residual[u][v] over edges (u, v) in path
    for each edge (u, v) in path
      residual[u][v] = residual[u][v] - b
      residual[v][u] = residual[v][u] + b
    total = total + b
    parent = BFS-PATH(residual, s, t)
  flow[u][v] = max(0, capacity[u][v] - residual[u][v]) for every u, v
  return total, flow
```

The last step turns leftover capacity back into flow. Taking `max(0, ...)`
drops entries that only came from backward edges.

### 3.1 Short trace

Use the lecture network with `s = 0`, `A = 1`, `B = 2`, and `t = 3`:

| Edge | `s -> A` | `s -> B` | `A -> B` | `A -> t` | `B -> t` |
|---|---|---|---|---|---|
| Capacity | 10 | 8 | 5 | 7 | 10 |

**TODO 3.1:** Trace Edmonds–Karp. The first round is done for you.

| Round | Path | Bottleneck | Total flow |
|---|---|---|---|
| 1 | `s -> A -> t` | 7 | 7 |
| 2 | `s -> B -> t` | 8 | 15 |
| 3 | `s -> A -> B -> t` | 2 | 17 |

After round 3, BFS cannot reach `t`. Which vertices can it reach? Use them
as `S`. List the edges from `S` to `T` and add their capacities. How does
this compare with the total flow?
BFS can reach s, A, and B, but cannot reach t.
S = {s, A, B}
T = {t}
The edges from S to T are A -> t and B -> t.
Cut capacity = 7 + 10 = 17.
The cut capacity equals the total flow of 17, confirming the max-flow min-cut theorem.

**TODO**

### 3.2 Implementation and analysis

**TODO 3.2:** Complete `edmonds_karp` in `network_flow.py`. Assume a square
matrix of nonnegative integers and `s != t`. Return the total flow and the
flow matrix. Keep `capacity` unchanged.

**TODO 3.3:** Answer each question.

1.  Why do we add `b` to `residual[v][u]`? What can go wrong without
    backward edges?

    We add b to residual[v][u] so that previously sent flow can be canceled or redirected if needed. Without backward edges, an earlier choice of augmenting path could prevent the algorithm from reaching the maximum possible flow.

2.  Consider the diamond network with `s -> A`, `s -> B`, `A -> t`, and
    `B -> t`, each with capacity `C`, plus `A -> B` with capacity 1. How
    many rounds does Edmonds–Karp take? Why could a version that picks *any*
    augmenting path take `2C` rounds?

   Edmonds-Karp takes 2 rounds for C > 0 because BFS selects the shortest paths, s -> A -> t and s -> B -> t. Each path has a bottleneck of C, giving a total flow of 2C.
A version that chooses any augmenting path could alternate between s -> A -> B -> t and s -> B -> A -> t, using the backward edge to cancel flow. Each round would increase the total flow by only 1, resulting in 2C rounds.

3.  Edmonds–Karp performs `O(VE)` rounds, and each call to `bfs_path` may
    scan the whole matrix. Give the total running time.

    Edmonds-Karp performs O(VE) rounds. Since the graph is represented using a capacity matrix, each BFS takes O(V^2) time. Multiplying these bounds gives O(VE * V^2) = O(V^3E) total running time, including matrix initialization for E >= 1.

---

## Check your implementations

From the `lab11` folder, run:

```bash
python3 dynamic_programming.py
python3 network_flow.py
```

The supplied checks cover the lecture examples, empty inputs, ties, and
items that cannot fit. The flow checks compare your total with the smallest
cut found by trying every split, then check each edge's capacity and that
each vertex passes on what it receives. Unfinished functions report
`[TODO]`. Complete the five implementations and the written answers.
