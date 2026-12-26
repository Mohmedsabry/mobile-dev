# Complexity and Core Data Structures

> **Status:** ✅ Written in full · **Time:** ~6 hours · **Prerequisites:** Phase 1 (Kotlin collections)

## Why it matters

Every collection you use in Kotlin is one of these data structures, and the choice affects:
- **performance** (`List.contains` in a loop is O(n²)),
- **memory** (boxed `List<Int>` vs `IntArray`),
- **correctness** (broken `equals`/`hashCode` makes items disappear from a `HashSet`).

Complexity analysis is the shared language for discussing these trade-offs in reviews and
interviews.

---

## 1. Complexity analysis

### Big-O, Big-Ω, Big-Θ
- **O(f(n))**: an **upper bound**. The algorithm grows **no faster** than f(n) (we usually mean
  the worst case).
- **Ω(f(n))**: a **lower bound**.
- **Θ(f(n))**: a **tight bound** (both).
- In practice, "O" is used loosely to mean the tight worst-case bound.

| Complexity | Name | n = 1,000 | n = 1,000,000 | Example |
|---|---|---|---|---|
| O(1) | constant | 1 | 1 | array index, HashMap get (average) |
| O(log n) | logarithmic | ~10 | ~20 | binary search, balanced BST ops, heap push/pop |
| O(n) | linear | 1,000 | 10⁶ | scanning a list |
| O(n log n) | linearithmic | ~10,000 | ~2×10⁷ | good sorting |
| O(n²) | quadratic | 10⁶ | 10¹² ❌ | nested loops, `list.contains` inside a loop |
| O(2ⁿ) | exponential | ❌ | ❌ | all subsets, naive recursion (Fibonacci) |
| O(n!) | factorial | ❌ | ❌ | all permutations |

A rule of thumb: about 10⁸ simple operations per second. So for n = 10⁵ you need O(n log n) or
better, and for n ≤ 20, exponential is fine.

### Rules
- Drop constants and lower-order terms: O(2n + 10) → O(n).
- Sequential steps add: O(n) + O(m) → O(n + m). Nested steps multiply: O(n × m).
- Recursion: count the calls × the work per call (or use the Master Theorem). For example, merge
  sort is T(n) = 2T(n/2) + O(n) → O(n log n).
- **Space complexity** counts extra memory, including the **recursion stack** (DFS on a skewed
  tree is O(n) stack).

### Amortized analysis
Some operations are occasionally expensive but cheap **on average over a sequence**.
- **Dynamic array append** (`ArrayList.add`): when full, it allocates a bigger array (about 1.5×
  in Java's ArrayList) and copies everything, which is O(n). But that happens rarely enough that
  **n appends cost O(n) in total, so each append is amortized O(1)**.
- **HashMap resize:** rehashing when the load factor is exceeded. Amortized O(1) per insert.
- Tip: pre-size when you know the size (`ArrayList(expectedSize)`, `HashMap(expectedSize)`), which
  avoids repeated resizing.

---

## 2. Arrays, dynamic arrays and linked lists

| Operation | Array / `ArrayList` | Linked list (`java.util.LinkedList`) |
|---|---|---|
| Access by index | **O(1)** | O(n) |
| Append at end | O(1) amortized | O(1) |
| Insert/remove at front | O(n) (shift) | **O(1)** |
| Insert/remove in middle (given position) | O(n) | O(1) once you have the node, O(n) to find it |
| Search | O(n) (O(log n) if sorted + binary search) | O(n) |
| Memory | compact, contiguous | each node = object header + value + 2 pointers (much more memory) |

### Cache locality: why arrays win in practice
CPUs load memory in **cache lines** (64 bytes). Iterating an array touches contiguous memory, so
the next elements are already in cache (prefetching). Linked list nodes are scattered across the
heap, which means a cache miss per node, often 10–100× slower than the Big-O suggests. **In
practice, `ArrayList`/`ArrayDeque` beat `LinkedList` almost always.** Kotlin's `ArrayDeque` gives
O(1) at both ends with array locality.

### Boxing
`List<Int>` stores `Integer` objects (16 bytes each + a 4–8 byte reference) instead of 4-byte
ints. `IntArray` is a primitive `int[]`. For large numeric data, `IntArray`/`LongArray`/`FloatArray`
use 4–6× less memory and avoid GC pressure. (Compose's `mutableIntStateOf` exists for the same
reason.)

---

## 3. Hash tables

### How `HashMap` works (Java/Kotlin JVM)
1. `key.hashCode()` → spread the bits (`h ^ (h >>> 16)`) → **bucket index = hash & (capacity − 1)**
   (the capacity is a power of 2).
2. Each bucket holds entries. **Collisions** (different keys, same bucket) are handled by
   **chaining**: a linked list in the bucket, which becomes a **red-black tree** when a bucket has
   more than 8 entries (Java 8+), so the worst case is O(log n) instead of O(n).
3. **Load factor** (default 0.75): when `size > capacity × 0.75`, the table **doubles** and
   rehashes.
4. `get(key)`: find the bucket, then compare with `hashCode` and **`equals`**.

Average **O(1)** get/put/remove. The worst case (all keys collide) is O(log n) with treeification.

Other collision strategies:
- **Open addressing** (linear/quadratic probing, Robin Hood hashing): entries stored in the array
  itself. Used by Python dicts and Android's `ArrayMap` (sort of: it's binary search over sorted
  hashes).
- Android's **`ArrayMap`/`SparseArray`** are memory-efficient for small maps (under ~1,000 entries).
  They're O(log n), but avoid entry objects and boxing (`SparseIntArray`).

### The equals/hashCode contract
1. If `a == b` (equals), then `a.hashCode() == b.hashCode()`. **Required.**
2. Equal hash codes don't imply equality (collisions are allowed).
3. Both must be **consistent over time** for objects used as keys.

```kotlin
// ❌ Mutable key: changing it after insertion "loses" it
data class Filter(var specialty: String)
val cache = hashMapOf(Filter("cardio") to results)
key.specialty = "derma"                     // hashCode changed → lookup goes to a different bucket
cache[key]                                  // null! and the entry is stuck in the old bucket

// ❌ Overriding equals without hashCode (in a regular class): HashSet allows "duplicates"
// ✅ Kotlin data classes generate both from primary-constructor properties — use vals
```

Kotlin specifics:
- `data class` generates `equals`/`hashCode`/`toString`/`copy` from primary constructor properties.
- Arrays inside data classes use **reference** equality: `data class X(val ids: IntArray)` compares
  arrays by identity. Use `List` or override.
- `hashMapOf`/`mutableMapOf` (a `LinkedHashMap` that preserves insertion order) / `HashMap`.
  `mutableMapOf` costs a bit more memory to keep the order.

### Sets
`HashSet` is a `HashMap` with dummy values: O(1) average `contains`. `LinkedHashSet` preserves
insertion order (Kotlin's `mutableSetOf` default). `TreeSet` is sorted, O(log n).

**A classic performance bug:**

```kotlin
val selectedIds: List<String> = …            // 5,000 items
doctors.filter { it.id in selectedIds }      // O(n × m) — 5,000 × 10,000 = 50M comparisons
val selected = selectedIds.toHashSet()       // O(m) once
doctors.filter { it.id in selected }         // O(n)
```

---

## 4. Stacks, queues, deques and priority queues

| Structure | Operations | Kotlin/JVM |
|---|---|---|
| Stack (LIFO) | push/pop/peek O(1) | `ArrayDeque` (`addLast`/`removeLast`). Avoid the legacy `java.util.Stack` (synchronized, extends Vector) |
| Queue (FIFO) | enqueue/dequeue O(1) | `ArrayDeque` (`addLast`/`removeFirst`) |
| Deque | both ends O(1) | `ArrayDeque` (a circular buffer) |
| Priority queue | push/pop O(log n), peek O(1) | `java.util.PriorityQueue` (binary heap) |
| Blocking queue (threads) | put/take with blocking | `LinkedBlockingQueue`, `ArrayBlockingQueue`. With coroutines → `Channel` |

### Binary heap
A **complete binary tree** stored in an array where each parent ≤ its children (min-heap).
- Node `i`: children at `2i + 1`, `2i + 2`, parent at `(i − 1) / 2`.
- **push:** append at the end, then **sift up** (swap with the parent while smaller). O(log n).
- **pop:** take the root, move the last element to the root, then **sift down** (swap with the
  smaller child). O(log n).
- **heapify** an array: O(n) (not n log n!) by sifting down from the middle.
- **Top-K pattern:** keep a **min-heap of size K** for the K largest. Each new element replaces the
  root if it's bigger. That's O(n log K) time and O(K) space.

Uses:
- scheduling (next appointment reminder),
- Dijkstra,
- merging K sorted streams,
- a running median (two heaps).

---

## 5. Trees

### Binary search tree (BST)
For every node, left subtree < node < right subtree. In-order traversal gives sorted order.
- Search/insert/delete: **O(h)** (h = height). Balanced → O(log n). Degenerate (inserting sorted
  data) → O(n), effectively a linked list.

### Balanced BSTs
- **Red-black trees:** keep height ≤ 2 log(n+1) through coloring rules and rotations.
  **Java's `TreeMap`/`TreeSet`** (and HashMap's treeified buckets) use them.
- **AVL trees:** more strictly balanced (faster lookups, slower inserts).
- **B-trees / B+trees:** wide nodes (many keys per node) to minimize disk reads. **Database
  indexes** (SQLite, Postgres) use them (file 06).

`TreeMap` gives O(log n) **ordered queries**:
- `floorKey(x)` (largest ≤ x), `ceilingKey(x)` (smallest ≥ x),
- `headMap`/`tailMap`/`subMap` (ranges),
- `firstKey`/`lastKey`.

For example, "the next available slot at or after 10:15" is a `TreeSet<LocalTime>.ceiling(10:15)`.

### Tries (prefix trees)
Each edge is a character, and paths spell words. Search/insert is O(L) (L = word length),
**independent of the number of words**. Use them for **autocomplete** ("doctors starting with
'Mo'"), spell checking and IP routing. Memory-heavy, but compressed variants (radix trees) help.

```kotlin
class Trie {
    private class Node { val children = HashMap<Char, Node>(); var isWord = false }
    private val root = Node()
    fun insert(word: String) { var n = root; for (c in word) n = n.children.getOrPut(c) { Node() }; n.isWord = true }
    fun startsWith(prefix: String): Boolean { var n = root; for (c in prefix) n = n.children[c] ?: return false; return true }
}
```

### Segment trees and Fenwick trees (overview)
Answer **range queries** (sum or min over [l, r]) with updates in O(log n). Rare in app code, but
they appear in competitive programming and in analytics systems.

---

## 6. Graphs

A graph is **vertices (nodes) + edges**, which can be directed or undirected, and weighted or
unweighted.

### Representations

| | Adjacency list (`Map<Node, List<Node>>` / `Array<MutableList<Int>>`) | Adjacency matrix (`Array(n) { BooleanArray(n) }`) |
|---|---|---|
| Space | O(V + E) | O(V²) |
| Check whether edge (u, v) exists | O(degree) | O(1) |
| Iterate neighbors | O(degree) | O(V) |
| Best for | **sparse graphs** (most real ones) | dense graphs, small V |

### Traversals

```kotlin
fun bfs(start: Int, adj: Array<List<Int>>): IntArray {          // shortest path (edges) in unweighted graph
    val dist = IntArray(adj.size) { -1 }.also { it[start] = 0 }
    val queue = ArrayDeque<Int>().apply { addLast(start) }
    while (queue.isNotEmpty()) {
        val u = queue.removeFirst()
        for (v in adj[u]) if (dist[v] == -1) { dist[v] = dist[u] + 1; queue.addLast(v) }
    }
    return dist
}

fun dfs(u: Int, adj: Array<List<Int>>, seen: BooleanArray) {    // connectivity, cycles, components
    seen[u] = true
    for (v in adj[u]) if (!seen[v]) dfs(v, adj, seen)
}
```

Both are O(V + E). BFS uses a queue (level by level), and DFS uses recursion or a stack (deep
first).

### Key graph problems (details in file 03)
- **Shortest path:**
  - BFS (unweighted),
  - **Dijkstra** (non-negative weights, O((V + E) log V) with a heap),
  - Bellman-Ford (negative weights),
  - A* (heuristic, used for maps).
- **Topological sort** (DAGs): ordering with dependencies, such as course prerequisites, build
  systems (Gradle's task graph!), or sync order (upload a patient before their appointments).
- **Union-find (disjoint set union):** connectivity queries, near O(1) with path compression +
  union by rank.
- **Minimum spanning tree:** Kruskal (sort edges + union-find), Prim (heap).
- **Cycle detection:** DFS with colors (directed), union-find (undirected).

Real graphs in your world:
- the **Gradle task graph** and **module dependency graph** (must be acyclic),
- the **Compose UI tree** (a tree is a graph),
- the **navigation graph**,
- social or referral networks,
- a clinic's floor map for wayfinding.

---

## 7. Kotlin collections mapped to data structures

| Kotlin | Underlying structure (JVM) | Key complexities |
|---|---|---|
| `listOf` / `mutableListOf` / `ArrayList` | dynamic array | get O(1), add O(1)*, insert front O(n), contains O(n) |
| `IntArray`, `Array<T>` | fixed array | get/set O(1) |
| `ArrayDeque` (kotlin.collections) | circular array | both ends O(1), get(i) O(1) |
| `java.util.LinkedList` | doubly linked list | ends O(1), get(i) O(n). Rarely the best choice |
| `mapOf` / `mutableMapOf` | `LinkedHashMap` (insertion-ordered hash table) | O(1) average |
| `hashMapOf` / `HashMap` | hash table (chaining + tree bins) | O(1) average |
| `sortedMapOf` / `java.util.TreeMap` | red-black tree | O(log n), ordered queries |
| `setOf` / `mutableSetOf` | `LinkedHashSet` | O(1) average |
| `hashSetOf` | `HashSet` | O(1) average |
| `sortedSetOf` / `TreeSet` | red-black tree | O(log n) |
| `java.util.PriorityQueue` | binary heap | push/pop O(log n), peek O(1) |
| `Sequence` | lazy iterator pipeline | each element flows through all steps; no intermediate lists |
| `kotlinx.collections.immutable` `persistentListOf` | persistent trie (HAMT/RRB-like) | efficient immutable "modifications" with structural sharing (Compose-stable) |
| Android `SparseArray`, `ArrayMap` | sorted arrays + binary search | memory-efficient for small maps, O(log n) |
| `ConcurrentHashMap` | segmented/striped hash table with CAS | thread-safe O(1) average |

(*amortized)

---

## Pitfalls

1. `list.contains` / `indexOf` inside loops (accidental O(n²)).
2. Mutable objects as HashMap keys.
3. `equals` without `hashCode` in custom classes.
4. `LinkedList` "for fast inserts" (slower in practice).
5. `List<Int>` for large numeric data (boxing).
6. Deep recursion on big inputs (StackOverflowError).
7. Assuming `PriorityQueue` iteration is sorted.
8. Forgetting recursion stack space in complexity analysis.

---

## Interview questions

1. What's amortized O(1)? Explain with ArrayList append.
2. How does HashMap work internally? What happens on collisions and resize?
3. What's the equals/hashCode contract? What breaks if you violate it?
4. ArrayList vs LinkedList in practice? What's cache locality?
5. How does a binary heap work? How do you get the top K elements efficiently?
6. When would you use a TreeMap? Name its useful query methods.
7. What's a trie good for?
8. Adjacency list vs matrix? BFS vs DFS?
9. Which Kotlin collection would you use for a stack, a queue, a heap, and a sorted map?

---

## Exercises

1. **HashMap from scratch.** Implement `MyHashMap<K, V>` with chaining, resize at load factor 0.75,
   and `get`/`put`/`remove`. Test it with collisions (a key class with a constant hashCode) and
   resize behavior.
2. **Binary heap.** Implement a min-heap (`push`, `pop`, `peek`, `heapify`) and use it for top-K
   frequent specialties from a list of appointments.
3. **Benchmark.** Benchmark `List.contains` vs `Set.contains` for 100k elements (use a
   Microbenchmark or `measureTimeMillis` with warmup), and `List<Int>` vs `IntArray` summation.
   Explain the results.
4. **Trie autocomplete.** Build a trie-based autocomplete for doctor names (with Arabic
   normalization from Phase 5, file 03) and return the top 5 by rating.
5. **TreeSet slots.** Given booked slot start times, use a `TreeSet` to find the next free slot
   after a given time in O(log n).

---

## Resources (with what you'll learn there)

### Books
- **Introduction to Algorithms, 4th ed.** (Cormen, Leiserson, Rivest, Stein: "CLRS")
  - The rigorous reference: asymptotic notation, amortized analysis, hash tables, heaps,
    red-black trees, B-trees, graphs. Use specific chapters, not cover to cover.
- **Algorithms, 4th ed.** (Sedgewick & Wayne) + **free site**: https://algs4.cs.princeton.edu/
  - Clear Java implementations of every structure (BSTs, red-black trees, hash tables, graphs)
    with visualizations. Great for a Kotlin developer.
- **The Algorithm Design Manual, 3rd ed.** (Steven Skiena)
  - Practical "war stories" and a catalog of problems → structures. Excellent intuition builder.
- **Grokking Data Structures** (Marcello La Rocca, Manning 2023)
  - An illustrated, approachable tour of core data structures.

### Online
- **VisuAlgo**: https://visualgo.net/
  - Animated visualizations of hash tables, heaps, BSTs, AVL, graphs, and sorting. See the
    operations step by step.
- **Big-O Cheat Sheet**: https://www.bigocheatsheet.com/
  - Complexities of common structures and sorts on one page.
- **Kotlin collections overview**: https://kotlinlang.org/docs/collections-overview.html
  - Collection types, read-only vs mutable, and implementations.
- **Java HashMap source code** (OpenJDK, `java/util/HashMap.java`)
  - Read the class comment and the `putVal`, `resize` and `treeifyBin` methods. Excellent learning.
- **MIT 6.006 Introduction to Algorithms (OpenCourseWare)**: https://ocw.mit.edu/courses/6-006-introduction-to-algorithms-spring-2020/
  - Free lectures on data structures, hashing, sorting, graphs and DP, with problem sets.
- **Android: ArrayMap and SparseArray**: https://developer.android.com/reference/android/util/ArrayMap
  - When Android's memory-optimized collections beat HashMap.

### Articles (search by exact title)
- **"What every programmer should know about memory"**, Ulrich Drepper (2007)
  - CPU caches, locality and why memory access patterns matter (long. Read sections 3 and 6).
- **"Bjarne Stroustrup: Why you should avoid linked lists"** (talk excerpt, GoingNative 2012)
  - A dramatic demonstration of vectors beating lists due to cache effects.
- **"Hash tables: a visual explanation"**, various (e.g., Sam Rose's "Hashing" interactive essay at
  samwho.dev/hashing)
  - Interactive explanation of hashing, collisions and load factors.

---

## Checklist

- [ ] I can analyze time and space complexity, including amortized
- [ ] I implemented a hash map and a heap from scratch
- [ ] I understand equals/hashCode and HashMap internals
- [ ] I can map any Kotlin collection to its structure and costs
- [ ] I answered all interview questions without notes

## My notes

_Write your 5-line summary here after finishing the file._
