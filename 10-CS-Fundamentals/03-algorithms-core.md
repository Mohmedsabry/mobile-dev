# Core Algorithms: Sorting, Searching, Recursion, DP, Graphs

> **Status:** ✅ Written in full · **Time:** ~8 hours · **Prerequisites:** file 02

## Why it matters

Algorithms are reusable problem-solving tools. In a booking app you'll literally need:
- **interval merging** (doctor schedules),
- **binary search** (finding slots),
- **greedy scheduling** (maximum non-overlapping appointments),
- **graph traversal** (dependency ordering in sync, navigation).

In interviews, these are the core of the coding round.

---

## 1. Sorting

| Algorithm | Time (avg / worst) | Space | Stable? | Notes |
|---|---|---|---|---|
| Insertion sort | O(n²) / O(n²) | O(1) | ✅ | fast for tiny or nearly-sorted arrays (used inside hybrid sorts) |
| **Merge sort** | O(n log n) / O(n log n) | O(n) | ✅ | divide, sort halves, merge. Predictable. Good for linked lists and external sorting |
| **Quicksort** | O(n log n) / O(n²) | O(log n) stack | ❌ | partition around a pivot. Fast in practice (cache-friendly). Random or median pivot avoids the worst case |
| **Heapsort** | O(n log n) / O(n log n) | O(1) | ❌ | heapify + repeated pop. In-place, but poor locality |
| **Counting / radix sort** | O(n + k) / O(d(n + k)) | O(n + k) | ✅ | non-comparison sorts for small integer ranges (ages, hours) |
| **TimSort** | O(n log n) / O(n log n), **O(n) on sorted data** | O(n) | ✅ | hybrid merge + insertion, exploits existing runs. **Java's `Arrays.sort(Object[])`, `Collections.sort` → Kotlin `sortedBy`, `sortWith`** |
| Dual-pivot quicksort | O(n log n) avg | O(log n) | ❌ | **Java's `Arrays.sort(int[])`** → Kotlin `IntArray.sort()` |

**Stability** means equal elements keep their original order. That matters for multi-key sorting:

```kotlin
// Sort doctors by rating desc, ties by name: either a combined comparator…
doctors.sortedWith(compareByDescending<Doctor> { it.rating }.thenBy { it.name })
// …or two stable sorts (secondary key first) — works because TimSort is stable
doctors.sortedBy { it.name }.sortedByDescending { it.rating }
```

### Merge sort (know how to write it)

```kotlin
fun mergeSort(a: IntArray): IntArray {
    if (a.size <= 1) return a
    val mid = a.size / 2
    val left = mergeSort(a.copyOfRange(0, mid))
    val right = mergeSort(a.copyOfRange(mid, a.size))
    val out = IntArray(a.size)
    var i = 0; var j = 0; var k = 0
    while (i < left.size && j < right.size) out[k++] = if (left[i] <= right[j]) left[i++] else right[j++]   // <= keeps stability
    while (i < left.size) out[k++] = left[i++]
    while (j < right.size) out[k++] = right[j++]
    return out
}
```

### Quickselect
The k-th smallest in **O(n) average** (partition like quicksort, recurse into one side). An
alternative to a heap for "Kth largest element".

---

## 2. Binary search and its variants

Binary search applies whenever there's a **monotonic predicate**: false…false, true…true. Find the
first `true`.

```kotlin
/** Lower bound: first index i with a[i] >= target (a.size if none). O(log n). */
fun lowerBound(a: IntArray, target: Int): Int {
    var lo = 0; var hi = a.size                  // search space [lo, hi)
    while (lo < hi) {
        val mid = lo + (hi - lo) / 2             // no overflow
        if (a[mid] < target) lo = mid + 1 else hi = mid
    }
    return lo
}
/** Upper bound: first index with a[i] > target. Count of target = upper - lower. */
```

This template (half-open interval, `lo < hi`, `hi = mid`) avoids most off-by-one bugs. Pick **one**
template and always use it.

### Search on the answer
When the answer is a number in a range and "is X feasible?" is monotonic:

```kotlin
// Minimum number of doctors needed so that all appointments of the day finish within `hours`,
// or classic: Koko Eating Bananas — minimum speed to finish piles in h hours.
fun minSpeed(piles: IntArray, h: Int): Int {
    var lo = 1; var hi = piles.max()
    while (lo < hi) {
        val speed = lo + (hi - lo) / 2
        val hoursNeeded = piles.sumOf { (it + speed - 1L) / speed }      // ceil division, Long to avoid overflow
        if (hoursNeeded <= h) hi = speed else lo = speed + 1              // feasible → try smaller
    }
    return lo
}
```

Other variants:
- rotated sorted arrays (check which half is sorted),
- peak finding,
- `TreeMap.floorKey`/`ceilingKey` as built-in binary searches.

---

## 3. Recursion, backtracking and memoization

### Recursion
Each recursive function needs:
1. a **base case**,
2. **progress** toward it,
3. **trust** in the recursive call (the "leap of faith").

Every recursion can be written iteratively with an explicit stack (useful for avoiding stack
overflow on deep inputs; Kotlin also has `DeepRecursiveFunction`).

### Backtracking: explore choices, undo, try the next

```kotlin
/** All subsets of specialties to filter by (2^n). */
fun subsets(items: List<String>): List<List<String>> {
    val result = mutableListOf<List<String>>()
    val current = mutableListOf<String>()
    fun backtrack(start: Int) {
        result += current.toList()                    // record current choice set
        for (i in start until items.size) {
            current += items[i]                       // choose
            backtrack(i + 1)                          // explore
            current.removeLast()                      // un-choose (backtrack)
        }
    }
    backtrack(0)
    return result
}
```

The template is **choose → explore → un-choose**. **Pruning** (stop early when a partial solution
can't work) is what makes backtracking practical (N-Queens, Sudoku, Combination Sum).

### Memoization
Cache the results of pure recursive calls with repeated arguments:

```kotlin
fun fib(n: Int, memo: HashMap<Int, Long> = HashMap()): Long =
    if (n < 2) n.toLong() else memo.getOrPut(n) { fib(n - 1, memo) + fib(n - 2, memo) }
// O(2^n) → O(n)
```

---

## 4. Dynamic programming

DP = **recursion + memoization**, or the equivalent **bottom-up table**. It applies when a problem
has:
1. **Optimal substructure:** the optimal solution is built from optimal sub-solutions.
2. **Overlapping subproblems:** the same subproblems recur.

### The recipe
1. **Define the state:** `dp[i]` = the answer for the prefix of length i (or `dp[i][j]` for two
   sequences or grids, or `dp[i][capacity]` for knapsack).
2. **The transition:** how `dp[i]` depends on smaller states.
3. **Base cases.**
4. **Order of computation** (bottom-up), or let recursion handle it (top-down).
5. **The answer location** (`dp[n]`, `max(dp)`, `dp[n][m]`).
6. **Optimize space** if only the last row or values are needed.

### Example: Coin Change (minimum coins), both ways

```kotlin
// Top-down (memoized recursion): natural to write
fun coinChangeTopDown(coins: IntArray, amount: Int): Int {
    val memo = IntArray(amount + 1) { -2 }                 // -2 = not computed
    fun solve(rem: Int): Int {
        if (rem == 0) return 0
        if (rem < 0) return -1
        if (memo[rem] != -2) return memo[rem]
        var best = Int.MAX_VALUE
        for (c in coins) { val sub = solve(rem - c); if (sub >= 0) best = minOf(best, sub + 1) }
        memo[rem] = if (best == Int.MAX_VALUE) -1 else best
        return memo[rem]
    }
    return solve(amount)
}

// Bottom-up (table): no recursion, often faster
fun coinChangeBottomUp(coins: IntArray, amount: Int): Int {
    val dp = IntArray(amount + 1) { amount + 1 }            // amount+1 = "infinity"
    dp[0] = 0
    for (a in 1..amount) for (c in coins) if (c <= a) dp[a] = minOf(dp[a], dp[a - c] + 1)
    return if (dp[amount] > amount) -1 else dp[amount]
}
// Time O(amount × coins), space O(amount)
```

### Classic DP families

| Family | State | Examples |
|---|---|---|
| 1D linear | `dp[i]` | Climbing Stairs, House Robber, Decode Ways, Word Break |
| Knapsack (0/1, unbounded) | `dp[i][cap]` → 1D | Partition Equal Subset Sum, Coin Change, Target Sum |
| Two sequences | `dp[i][j]` | **LCS**, **Edit Distance** (fuzzy search for doctor names!), Interleaving String |
| Subsequence | `dp[i]` = best ending at i | **LIS** (O(n log n) with patience sorting + binary search) |
| Grid | `dp[r][c]` | Unique Paths, Minimum Path Sum |
| Intervals | `dp[l][r]` | Burst Balloons, Palindromic substrings |
| State machine | `dp[i][state]` | Stock buy/sell with cooldown |

**Edit distance** is directly useful: "Did you mean Dr. Mohamed?" for misspelled searches
(Levenshtein distance between query and names, with thresholds).

---

## 5. Greedy algorithms and interval scheduling

**Greedy** means making the locally optimal choice at each step. It works when you can **prove**
that local choices lead to a global optimum (an exchange argument). Otherwise it's just a
heuristic.

### Interval problems: very relevant to appointments

```kotlin
data class Interval(val start: Int, val end: Int)   // minutes from midnight, [start, end)

/** Merge overlapping busy intervals of a doctor's day. O(n log n). */
fun merge(intervals: List<Interval>): List<Interval> {
    if (intervals.isEmpty()) return emptyList()
    val sorted = intervals.sortedBy { it.start }
    val result = mutableListOf(sorted.first())
    for (cur in sorted.drop(1)) {
        val last = result.last()
        if (cur.start <= last.end) result[result.lastIndex] = Interval(last.start, maxOf(last.end, cur.end))  // overlap → extend
        else result += cur
    }
    return result
}

/** Free slots of `duration` within working hours, given busy intervals. */
fun freeSlots(work: Interval, busy: List<Interval>, duration: Int): List<Interval> {
    val slots = mutableListOf<Interval>()
    var cursor = work.start
    for (b in merge(busy)) {
        if (b.end <= work.start || b.start >= work.end) continue
        var t = cursor
        while (t + duration <= minOf(b.start, work.end)) { slots += Interval(t, t + duration); t += duration }
        cursor = maxOf(cursor, b.end)
    }
    var t = cursor
    while (t + duration <= work.end) { slots += Interval(t, t + duration); t += duration }
    return slots
}

/** Max number of non-overlapping appointments (activity selection): greedy by earliest END. */
fun maxNonOverlapping(intervals: List<Interval>): Int {
    var count = 0; var lastEnd = Int.MIN_VALUE
    for (iv in intervals.sortedBy { it.end }) if (iv.start >= lastEnd) { count++; lastEnd = iv.end }
    return count
}

/** Minimum rooms/doctors needed for overlapping appointments (Meeting Rooms II): sweep line. */
fun minRooms(intervals: List<Interval>): Int {
    val events = intervals.flatMap { listOf(it.start to +1, it.end to -1) }
        .sortedWith(compareBy<Pair<Int, Int>> { it.first }.thenBy { it.second })   // end (-1) before start (+1) at same time
    var current = 0; var max = 0
    for ((_, delta) in events) { current += delta; max = maxOf(max, current) }
    return max
}
```

Why "earliest end" works for activity selection: finishing earliest leaves the most room for the
remaining intervals. If an optimal solution picks a different first interval, swapping in the
earliest-ending one never reduces the count (the exchange argument).

Other greedy classics:
- Jump Game,
- Gas Station,
- Huffman coding,
- Dijkstra (greedy + heap),
- Kruskal/Prim MST,
- making change with canonical coin systems (fails for arbitrary coins, where you need DP!).

---

## 6. Graph algorithms

### Dijkstra: shortest paths with non-negative weights

```kotlin
/** adj[u] = list of (v, weightMinutes). Returns shortest time from source to every node. */
fun dijkstra(adj: Array<List<Pair<Int, Int>>>, source: Int): IntArray {
    val dist = IntArray(adj.size) { Int.MAX_VALUE }.also { it[source] = 0 }
    val pq = java.util.PriorityQueue<IntArray>(compareBy { it[1] })       // [node, distance]
    pq.add(intArrayOf(source, 0))
    while (pq.isNotEmpty()) {
        val (u, d) = pq.poll().let { it[0] to it[1] }
        if (d > dist[u]) continue                                          // stale entry (lazy deletion)
        for ((v, w) in adj[u]) {
            val nd = d + w
            if (nd < dist[v]) { dist[v] = nd; pq.add(intArrayOf(v, nd)) }
        }
    }
    return dist
}
// O((V + E) log V). Negative weights → Bellman-Ford O(VE). All pairs → Floyd-Warshall O(V^3).
```

Use case: "shortest walking route between departments in a hospital map" (nodes = junctions,
weights = walking minutes). **A\*** adds a heuristic (straight-line distance) to explore toward
the goal faster. That's what map routing uses.

### Topological sort (Kahn's algorithm)

```kotlin
/** Order sync entities so dependencies upload first; returns null if there is a cycle. */
fun topoSort(n: Int, edges: List<Pair<Int, Int>>): List<Int>? {        // edge (a, b): a before b
    val adj = Array(n) { mutableListOf<Int>() }; val indegree = IntArray(n)
    for ((a, b) in edges) { adj[a] += b; indegree[b]++ }
    val queue = ArrayDeque((0 until n).filter { indegree[it] == 0 })
    val order = mutableListOf<Int>()
    while (queue.isNotEmpty()) {
        val u = queue.removeFirst(); order += u
        for (v in adj[u]) if (--indegree[v] == 0) queue.addLast(v)
    }
    return if (order.size == n) order else null                         // cycle detected
}
```

Real uses:
- Gradle task ordering,
- module build order,
- sync dependency order (clinic → doctor → schedule → appointment),
- course prerequisites.

### Union-find (disjoint set union)

```kotlin
class UnionFind(n: Int) {
    private val parent = IntArray(n) { it }; private val rank = IntArray(n)
    fun find(x: Int): Int { if (parent[x] != x) parent[x] = find(parent[x]); return parent[x] }   // path compression
    fun union(a: Int, b: Int): Boolean {
        val ra = find(a); val rb = find(b); if (ra == rb) return false
        when { rank[ra] < rank[rb] -> parent[ra] = rb; rank[ra] > rank[rb] -> parent[rb] = ra
               else -> { parent[rb] = ra; rank[ra]++ } }
        return true
    }
}
// Nearly O(1) amortized per operation (inverse Ackermann).
```

Uses:
- connected components,
- detecting cycles in undirected graphs,
- Kruskal's MST,
- merging duplicate patient records (records linked by the same phone or email → one person).

### Minimum spanning tree
- **Kruskal:** sort edges by weight and add each edge if it connects two components
  (union-find). O(E log E).
- **Prim:** grow the tree from a node with a min-heap of edges. O(E log V).
- Use: connecting clinics with the minimum total cable or courier route cost (rare in apps, common
  in interviews).

---

## Pitfalls

1. Off-by-one errors in binary search. Pick one template.
2. Integer overflow in `mid` or sums.
3. Greedy without proof (it fails on some inputs).
4. DP without a clear state definition (bugs and confusion).
5. Forgetting to un-choose in backtracking.
6. Dijkstra with negative weights.
7. Unstable sorts when stability matters.
8. Recursion depth overflow on large inputs.
9. Time zones and DST in "interval" problems with real dates. Convert to a consistent timeline
   first.

---

## Interview questions

1. Compare merge sort, quicksort and heapsort. What does Kotlin use?
2. What's sort stability, and when does it matter?
3. Write lower bound binary search. What's "binary search on the answer"?
4. How do you recognize a DP problem? Top-down vs bottom-up?
5. Explain edit distance and where it's useful in an app.
6. Why does earliest-end-time greedy maximize non-overlapping intervals?
7. How would you find free slots in a doctor's day?
8. Dijkstra: how does it work, and what's its complexity? When does it fail?
9. What's topological sort? Give real examples.
10. What does union-find do, and why is it so fast?

---

## Exercises

1. **Scheduling suite.** Implement `merge`, `freeSlots`, `maxNonOverlapping` and `minRooms` for a
   doctor's day with tests (edge cases: touching intervals, empty, all-day busy, slots crossing the
   end of work).
2. **Dijkstra on a clinic map.** Model a small hospital (10–15 nodes, walking minutes) and find the
   shortest path, with path reconstruction (store the predecessor).
3. **Coin change both ways.** Implement top-down and bottom-up. Compare speed for amount = 10,000
   and explain the difference.
4. **Fuzzy search.** Implement Levenshtein distance and suggest doctor names within distance 2 of a
   query.
5. **Sync order.** Model entity dependencies for the outbox (Phase 4, file 07) and order uploads
   with topological sort. Detect cycles.

---

## Resources (with what you'll learn there)

### Books
- **Introduction to Algorithms (CLRS), 4th ed.**: chapters on sorting (2, 6–8), DP (14), greedy
  (15), graphs (20–23)
  - Proofs of correctness and complexity for every algorithm here.
- **Algorithms, 4th ed.** (Sedgewick & Wayne) + **Coursera "Algorithms, Part I & II"** (Princeton,
  free to audit)
  - Superb lectures on sorting, searching, union-find (lecture 1!), graphs, shortest paths, MST.
- **Algorithm Design** (Kleinberg & Tardos)
  - The best treatment of greedy proofs (exchange arguments), interval scheduling, and DP design.
- **Dynamic Programming for Coding Interviews** (Meenakshi & Kamal Rawat)
  - A focused, example-driven guide from recursion to DP.

### Online
- **CP-Algorithms**: https://cp-algorithms.com/
  - Detailed articles on Dijkstra, union-find, topological sort, binary search, DP techniques, with
    proofs and code.
- **VisuAlgo**: https://visualgo.net/ (sorting, graph traversal, SSSP and MST animations)
- **NeetCode roadmap videos** (https://neetcode.io/roadmap)
  - Pattern-based explanations of intervals, DP, graphs and backtracking problems.
- **Kotlin `sortedWith`, `binarySearch` docs**: https://kotlinlang.org/api/core/kotlin-stdlib/kotlin.collections/
  - Built-in sorting and searching APIs and their contracts.
- **MIT 6.006 lectures on DP** (Erik Demaine's "SRTBOT" framework)
  - A systematic way to define subproblems, relations, topological order, base cases, original
    problem, and time.

### Articles (search by exact title)
- **"Binary Search: a template that works"**, LeetCode discuss ("Powerful Ultimate Binary Search
  Template")
  - One template that solves dozens of binary search variants, with search-on-answer examples.
- **"DP patterns"**, LeetCode discuss ("Dynamic Programming Patterns" by aatalyk)
  - DP problems grouped into families with transition templates.
- **"TimSort"**, Tim Peters' original description (listsort.txt in CPython)
  - How runs, galloping and merge rules make TimSort fast on real data.
- **"Interval scheduling"**, Wikipedia
  - Variants (weighted, multiple resources) and their algorithms. Relevant to booking systems.

---

## Checklist

- [ ] I can implement and compare the main sorts
- [ ] I have one reliable binary search template
- [ ] I can design DP solutions from state → transition
- [ ] I built and tested the appointment interval algorithms
- [ ] I implemented Dijkstra, topological sort and union-find

## My notes

_Write your 5-line summary here after finishing the file._
