# DSA Practice Plan (Parallel Track, All Year)

> **Status:** ✅ Written in full · **Time:** ~1.5 hours/week all year (2 problems/week) · **Prerequisites:** Phase 1 (Kotlin)

## Why it matters

Data structures and algorithms (DSA) interviews are still the gate at many companies, especially
international and big-tech roles. More importantly, DSA thinking makes you better at real
problems:
- merging appointment slots (intervals),
- searching doctors (tries, binary search),
- sync ordering (topological sort),
- caching (LRU = hash map + linked list).

The secret isn't solving 1,000 problems. It's **learning ~15 patterns deeply** and practicing
them **consistently**: 2 problems a week, every week, about 90 problems in a year.

---

## 1. The weekly rhythm

| Day | Activity | Time |
|---|---|---|
| Problem 1 | new problem from this week's pattern, **timed** (30–45 min) | 45 min |
| Problem 2 | second problem, same or previous pattern | 45 min |
| Review (end of week) | re-solve one problem from 2–4 weeks ago **without looking** (spaced repetition) | 15–20 min |

Rules:
- **Stuck for 25 minutes?** Read a hint (not the full solution). Stuck for 45? Read the solution,
  **understand it, close it, and re-implement it from scratch**. Then add it to your revisit list
  in 1 week.
- **Write Kotlin, by hand first** (or in a plain editor without autocomplete) once a week, to
  simulate interviews.
- **Always state the complexity** (time and space) before running your code.

---

## 2. The problem-solving routine (use it every time)

1. **Clarify.** Restate the problem. Ask about input sizes, ranges, duplicates, negatives, empty
   input, sortedness, and the expected output format. (In interviews, these questions are scored.)
2. **Examples.** Work through 2–3 examples by hand, including an **edge case** (empty, one
   element, all equal, very large).
3. **Brute force.** State the naive solution and its complexity. This proves understanding and
   gives a fallback.
4. **Optimize.** Look for the pattern (see section 3). Ask yourself:
   - Sorted? → binary search / two pointers.
   - Contiguous subarray? → sliding window / prefix sums.
   - "Top K"? → heap.
   - All combinations? → backtracking.
   - Overlapping subproblems? → DP.
   - Relationships/dependencies? → graph.
5. **Code.** Use clean names and small helper functions. Talk through your code as you write.
6. **Test.** Trace your examples through the code **line by line**. Check edge cases. Fix bugs
   before running.
7. **Complexity.** Time and space, and discuss trade-offs and possible improvements.

---

## 3. The 15 core patterns

| # | Pattern | Recognize it when… | Classic problems |
|---|---|---|---|
| 1 | **Two pointers** | sorted array/string, pairs, in-place partitioning, palindromes | Two Sum II, 3Sum, Container With Most Water, Valid Palindrome, Remove Duplicates |
| 2 | **Sliding window** | contiguous subarray/substring with a constraint (max/min length, at most K distinct) | Longest Substring Without Repeating Characters, Minimum Window Substring, Max Sum Subarray of Size K |
| 3 | **Fast & slow pointers** | cycles in linked lists or sequences, middle of a list | Linked List Cycle (I/II), Happy Number, Middle of the Linked List |
| 4 | **Merge intervals** | overlapping ranges, scheduling | Merge Intervals, Insert Interval, Meeting Rooms I/II, Non-overlapping Intervals |
| 5 | **Cyclic sort** | numbers in range 1..n, find missing/duplicate | Missing Number, Find All Duplicates, First Missing Positive |
| 6 | **In-place linked list reversal** | reverse a list or parts of it | Reverse Linked List (I/II), Reverse Nodes in k-Group |
| 7 | **BFS (tree/graph)** | level order, shortest path in unweighted graphs, "minimum steps" | Binary Tree Level Order, Rotting Oranges, Word Ladder |
| 8 | **DFS (tree/graph)** | paths, connected components, exhaustive tree exploration | Path Sum, Number of Islands, Max Depth, Validate BST |
| 9 | **Two heaps** | median of a stream, balance two halves | Find Median from Data Stream, Sliding Window Median |
| 10 | **Subsets / backtracking** | all combinations, permutations, constraint satisfaction | Subsets, Permutations, Combination Sum, N-Queens, Word Search |
| 11 | **Modified binary search** | sorted or rotated arrays, "minimum X such that…" (search on answer) | Search in Rotated Sorted Array, Find Peak Element, Koko Eating Bananas |
| 12 | **Top-K elements** | K largest/smallest/frequent | Kth Largest Element, Top K Frequent Elements, K Closest Points |
| 13 | **K-way merge** | merging K sorted lists or arrays | Merge K Sorted Lists, Kth Smallest in Sorted Matrix |
| 14 | **Dynamic programming** | optimal value or count, overlapping subproblems: knapsack, LCS, grids, sequences | Climbing Stairs, House Robber, Coin Change, LIS, LCS, Edit Distance, Unique Paths |
| 15 | **Graphs: topological sort, union-find, Dijkstra** | dependencies/ordering, connectivity, weighted shortest paths | Course Schedule (I/II), Number of Provinces, Redundant Connection, Network Delay Time |

Supporting techniques: **hashing** (frequency maps), **prefix sums**, **monotonic stack**
(Next Greater Element, Daily Temperatures), **bit manipulation** (Single Number), and **tries**
(Implement Trie, Word Search II).

---

## 4. Kotlin idioms for interviews

```kotlin
// Arrays: prefer IntArray for performance (no boxing)
val nums = intArrayOf(3, 1, 2)
val dp = IntArray(n + 1) { Int.MAX_VALUE }
val grid = Array(rows) { IntArray(cols) }
nums.sort(); nums.sortDescending()

// Lists & conversions
val list = nums.toMutableList(); val arr = list.toIntArray()

// Hash map with counting
val freq = HashMap<Char, Int>()
for (c in s) freq[c] = (freq[c] ?: 0) + 1                  // or freq.merge(c, 1, Int::plus)
val freq2 = s.groupingBy { it }.eachCount()                 // concise (allocates more)

// Stack / queue / deque: ArrayDeque for all three
val stack = ArrayDeque<Int>(); stack.addLast(1); stack.removeLast(); stack.last()
val queue = ArrayDeque<Int>(); queue.addLast(1); queue.removeFirst()

// Priority queue (min-heap by default)
val minHeap = java.util.PriorityQueue<Int>()
val maxHeap = java.util.PriorityQueue<Int>(compareByDescending { it })
val byDistance = java.util.PriorityQueue<IntArray>(compareBy { it[0] * it[0] + it[1] * it[1] })

// Sorted map/set (red-black tree): floor/ceiling queries in O(log n)
val tree = java.util.TreeMap<Int, String>(); tree.floorKey(10); tree.ceilingEntry(5)
val sortedSet = sortedSetOf(5, 1, 3)                        // java.util.TreeSet

// Strings
val sb = StringBuilder(); sb.append('a').reverse()
val chars = s.toCharArray(); chars.sort(); String(chars)
val counts = IntArray(26); for (c in s) counts[c - 'a']++

// Pairs and sorting by multiple keys
intervals.sortWith(compareBy<IntArray> { it[0] }.thenBy { it[1] })

// Binary search built-ins
val idx = sortedList.binarySearch(target)                    // negative (-(insertion point) - 1) if absent

// Memoization
val memo = HashMap<Pair<Int, Int>, Long>()
fun ways(i: Int, j: Int): Long = memo.getOrPut(i to j) { /* … */ 0L }

// Recursion depth: deep recursion may overflow the stack; use iterative DFS with ArrayDeque, or DeepRecursiveFunction
val dfs = DeepRecursiveFunction<Int, Int> { node -> /* callRecursive(child) */ 0 }
```

Common gotchas:
- `Int` overflow: use `Long` for sums and products of large values, and `mid = lo + (hi - lo) / 2`.
- `List<Int>` boxes every element, so prefer `IntArray` in hot loops.
- `==` on arrays compares references. Use `contentEquals`.
- `java.util.PriorityQueue` iteration order isn't sorted (only `poll` order is).

---

## 5. The tracking log

Keep `F:\DevMastery\10-CS-Fundamentals\dsa-log.md` (create it in week 1):

```markdown
| Week | Problem | Link | Pattern | Difficulty | Time | Solved alone? | Mistakes / insight | Revisit on |
|------|---------|------|---------|-----------|------|---------------|--------------------|------------|
| 1 | Two Sum | leetcode.com/problems/two-sum | hashing | Easy | 12m | ✅ | complement map, one pass | wk 3 |
| 1 | Valid Palindrome | … | two pointers | Easy | 18m | ✅ | skip non-alphanumerics carefully | wk 3 |
| 2 | Longest Substring Without Repeating | … | sliding window | Medium | 40m | ❌ hint | shrink window when duplicate; store last index | wk 3, wk 6 |
```

The **"Mistakes / insight"** column is the most valuable. Re-read it before interviews.

---

## 6. The 46-week plan

### Weeks 1–8: arrays, strings, hashing, two pointers, sliding window (16 problems)
Two Sum · Contains Duplicate · Valid Anagram · Group Anagrams · Top K Frequent Elements (hashing
version) · Product of Array Except Self · Valid Palindrome · Two Sum II · 3Sum · Container With
Most Water · Best Time to Buy and Sell Stock · Longest Substring Without Repeating Characters ·
Longest Repeating Character Replacement · Permutation in String · Minimum Window Substring ·
Longest Consecutive Sequence

### Weeks 9–16: linked lists, stacks, queues, binary search, intervals (16 problems)
Reverse Linked List · Merge Two Sorted Lists · Linked List Cycle · Reorder List · Remove Nth Node
From End · LRU Cache (hash map + doubly linked list: **very common in mobile interviews**) · Valid
Parentheses · Min Stack · Daily Temperatures (monotonic stack) · Evaluate Reverse Polish Notation ·
Binary Search · Search in Rotated Sorted Array · Find Minimum in Rotated Sorted Array · Koko Eating
Bananas · Merge Intervals · Meeting Rooms II

### Weeks 17–28: trees, BFS/DFS, heaps, backtracking, tries (24 problems)
Invert Binary Tree · Maximum Depth · Same Tree · Subtree of Another Tree · Lowest Common Ancestor
(BST) · Binary Tree Level Order Traversal · Binary Tree Right Side View · Validate BST · Kth
Smallest in a BST · Construct Tree from Preorder and Inorder · Binary Tree Maximum Path Sum ·
Serialize and Deserialize Binary Tree · Kth Largest Element in an Array · K Closest Points to
Origin · Find Median from Data Stream · Merge K Sorted Lists · Task Scheduler · Subsets ·
Permutations · Combination Sum · Word Search · Implement Trie · Design Add and Search Words ·
Number of Islands

### Weeks 29–40: graphs and dynamic programming (24 problems)
Clone Graph · Rotting Oranges · Pacific Atlantic Water Flow · Course Schedule · Course Schedule II
· Number of Connected Components (union-find) · Redundant Connection · Network Delay Time
(Dijkstra) · Cheapest Flights Within K Stops · Word Ladder · Climbing Stairs · House Robber · House
Robber II · Coin Change · Longest Increasing Subsequence · Word Break · Unique Paths · Longest
Common Subsequence · Partition Equal Subset Sum · Decode Ways · Edit Distance · Maximum Product
Subarray · Jump Game · Interleaving String

### Weeks 41–46: mixed timed mock interviews (10 problems)
Two random problems per session from your log's weakest patterns, **45 minutes each, talking out
loud**, ideally with a friend or a mock interview platform (Pramp, interviewing.io, or a peer).
Include one **mobile-flavored design-and-code** problem (implement an LRU image cache, a rate
limiter, a debounced search, an undo stack).

(Problem lists are based on the widely used **NeetCode 150 / Blind 75** sets. Feel free to swap
equivalent problems.)

---

## 7. Mobile interview specifics

Mobile interviews often mix DSA with practical coding:
- **Implement a data structure used in apps:** LRU cache, a debouncer, a thread-safe in-memory
  cache with TTL (Phase 5), a simple event bus, an undo/redo stack.
- **Practical coding exercises:** build a small screen (fetch list, show, search) in 60–90 min,
  or a take-home project. Architecture, tests and code quality are judged **more** than
  algorithms here.
- **Concurrency questions:** coroutines, race conditions (file 04).
- Big tech still asks standard LeetCode-style medium problems. Mid-size companies and startups lean
  toward practical exercises.

---

## Pitfalls

1. Grinding hundreds of random problems without learning patterns.
2. Reading solutions too quickly (no struggle means no learning) or too late (wasted hours).
3. Never revisiting solved problems (you forget in weeks).
4. Silent solving: interviews require **talking through** your thinking.
5. Skipping complexity analysis.
6. Using only `List<Int>` and boxed types in performance-sensitive solutions.
7. Practicing only in an IDE with autocomplete.

---

## Interview questions (meta)

1. How do you approach a problem you've never seen?
2. How do you recognize a sliding window vs a two-pointer problem?
3. When is DP applicable? How do you find the state and the transition?
4. Implement an LRU cache. What's the complexity of `get` and `put`?
5. Which Kotlin collections map to heap, stack, queue and balanced BST?

---

## Exercises

- [ ] Create `dsa-log.md` and log every problem from week 1.
- [ ] Weeks 1–8: 16 problems (arrays, strings, hashing, two pointers, sliding window).
- [ ] Weeks 9–16: 16 problems (linked lists, stacks, queues, binary search, intervals).
- [ ] Weeks 17–28: 24 problems (trees, BFS/DFS, heaps, backtracking, tries).
- [ ] Weeks 29–40: 24 problems (graphs, DP).
- [ ] Weeks 41–46: 10 mixed timed mocks, talking out loud.
- [ ] Implement an LRU cache in Kotlin from scratch with tests (and compare it with `LinkedHashMap(accessOrder = true)`).

---

## Resources (with what you'll learn there)

### Practice platforms
- **NeetCode**: https://neetcode.io/
  - The NeetCode 150 / Blind 75 roadmap organized by pattern, with a free video explanation for
    every problem. **Your main map.**
- **LeetCode**: https://leetcode.com/
  - The standard practice platform. Supports Kotlin. Use the "Explore" cards for topic intros and
    company tags (premium) for targeted prep.
- **Tech Interview Handbook**: https://www.techinterviewhandbook.org/
  - Free guide: study plans, the original Blind 75 list, the algorithm cheatsheets per topic, and
    behavioral prep.
- **Grokking the Coding Interview patterns** (DesignGurus.io, paid; the pattern list is widely
  mirrored for free)
  - The origin of the "14–16 patterns" approach used in this file.
- **Kotlin for competitive programming**: https://kotlinlang.org/docs/competitive-programming.html
  - Fast input reading and idiomatic Kotlin for algorithmic problems.

### Books
- **Cracking the Coding Interview, 6th ed.** (Gayle Laakmann McDowell)
  - The interview process, how to approach problems, and 189 problems with solutions. The classic.
- **Beyond Cracking the Coding Interview** (McDowell, Aline Lerner, Mike Mroczka, Nil Mamano, 2025)
  - An updated approach: problem-solving "boosters", pattern recognition, and modern interview
    realities.
- **Elements of Programming Interviews (in Java)** (Aziz, Lee, Prakash)
  - Harder, deeper problems with rigorous solutions. Good after you're comfortable.
- **Grokking Algorithms, 2nd ed.** (Aditya Bhargava)
  - An illustrated, gentle introduction to core algorithms. Perfect if you feel rusty.

### Articles and videos (search by exact title)
- **"How to use LeetCode effectively"** / **"The LeetCode patterns"**, Sean Prashad
  (seanprashad.com/leetcode-patterns)
  - Problems grouped by pattern, with hints on recognizing each pattern.
- **"14 Patterns to Ace Any Coding Interview Question"**, Fahim ul Haq (HackerNoon)
  - The original article describing the pattern approach.
- **"Mobile system design and coding interviews"**, Tech Interview Handbook / "Mobile System
  Design Interview" (Manuel Barbero and Tjeerd in 't Veen, ByteByteGo, 2023 book)
  - What mobile-specific interviews look like (covered further in Phase 13).

---

## Checklist

- [ ] I follow the 2-problems-per-week rhythm with a log
- [ ] I can name and recognize all 15 patterns
- [ ] I use the problem-solving routine out loud
- [ ] I implemented an LRU cache from scratch
- [ ] I completed timed mock interviews

## My notes

_Write your 5-line summary here after finishing the file._
