# Time & Space Complexity: Complete Guide (Big-O + Tricks)

## 1. What Big-O measures
Big-O describes how work grows as input size n grows. It does not measure exact seconds.

| Notation | Meaning |
|---|---|
| O (Big-O) | Upper bound (worst case) |
| Ω (Omega) | Lower bound (best case) |
| Θ (Theta) | Tight bound |

Rules:
1. Drop constants: O(2n) → O(n)
2. Drop lower-order terms: O(n² + n) → O(n²)
3. Different inputs stay separate: O(a + b) sequential, O(a × b) nested

## 2. Complexity ladder
| Big-O | Name | Example |
|---|---|---|
| O(1) | Constant | Index, hash lookup |
| O(log n) | Log | Binary search |
| O(√n) | Root | Prime check |
| O(n) | Linear | Single loop |
| O(n log n) | Linearithmic | Merge sort, sorted() |
| O(n²) | Quadratic | Nested loops |
| O(n³) | Cubic | Floyd-Warshall |
| O(2ⁿ) | Exponential | Subsets, naive Fibonacci |
| O(n!) | Factorial | Permutations |

## 3. Loop patterns
- Single loop → O(n)
- Nested loops → multiply → O(n²)
- Triangular `for j in range(i, n)` → n(n+1)/2 → still O(n²)
- Sequential loops → add, keep biggest
- Halving/doubling (`i //= 2`, `i *= 2`) → O(log n)
- `while i*i <= n` → O(√n)
- Outer n × inner halving → O(n log n)
- `for i in 1..n: for j in range(i, n+1, i)` → harmonic sum → O(n log n)

## 4. Recursion
Time = (number of calls) × (work per call). Branching b, depth d → ~O(bᵈ).

| Recurrence | Example | Complexity |
|---|---|---|
| T(n-1) + O(1) | Factorial | O(n) |
| T(n/2) + O(1) | Binary search | O(log n) |
| 2T(n/2) + O(n) | Merge sort | O(n log n) |
| 2T(n/2) + O(1) | Tree traversal | O(n) |
| 2T(n-1) + O(1) | Naive Fib, subsets | O(2ⁿ) |
| T(n-1) + O(n) | Selection-style | O(n²) |
| n·T(n-1) | Permutations | O(n!) |

Master Theorem, T(n) = aT(n/b) + O(nᵈ):
- d > log_b(a) → O(nᵈ)
- d = log_b(a) → O(nᵈ log n)
- d < log_b(a) → O(n^(log_b a))

## 5. Space complexity
| Source | Cost |
|---|---|
| Few variables | O(1) |
| Array/dict of n | O(n) |
| n×m matrix | O(n·m) |
| Recursion stack | O(max depth) ⚠️ |

- Balanced tree DFS → O(log n) stack; skewed → O(n)
- Python recursion limit ≈ 1000 → `sys.setrecursionlimit(10**6)` or go iterative
- Trade space for time: Two Sum O(n²)/O(1) → hashmap O(n)/O(n). Fibonacci with two variables → O(n)/O(1)

## 6. Amortized
- `list.append` → amortized O(1) (occasional resize)
- Monotonic stack / sliding window / two pointers → O(n), because each element is pushed/popped/moved at most once in total
- A nested loop does NOT automatically mean O(n²). Ask how many times the inner loop runs in total.

## 7. Python built-ins
**List:** index/len O(1); append/pop() O(1) amortized; pop(0)/insert(0) O(n) ⚠️; `in`/index/remove O(n) ⚠️; slice O(k); sort O(n log n); min/max/sum O(n)
**Dict/Set:** lookup/insert/delete/`in` O(1) avg, O(n) worst
**deque:** append/appendleft/pop/popleft O(1). Use it for BFS
**heapq:** push/pop O(log n); peek O(1); heapify O(n); nlargest(k) O(n log k)
**String:** concat O(n+m); `s += c` in loop → O(n²) total, use `''.join()`; `sub in s` O(n·m) worst

## 8. Data structures
| Structure | Access | Search | Insert | Delete |
|---|---|---|---|---|
| Array | O(1) | O(n) | O(n) | O(n) |
| Linked List | O(n) | O(n) | O(1)* | O(1)* |
| Stack/Queue | O(n) | O(n) | O(1) | O(1) |
| Hash Map | — | O(1) avg | O(1) avg | O(1) avg |
| Balanced BST | O(log n) | O(log n) | O(log n) | O(log n) |
| Heap | O(1) top | O(n) | O(log n) | O(log n) |
| Trie | — | O(L) | O(L) | O(L) |

## 9. Algorithms
| Algorithm | Time | Space |
|---|---|---|
| Binary Search | O(log n) | O(1) |
| Bubble/Selection/Insertion | O(n²) | O(1) |
| Merge Sort | O(n log n) | O(n) |
| Quick Sort | O(n log n) avg / O(n²) worst | O(log n) |
| Heap Sort | O(n log n) | O(1) |
| Counting Sort | O(n+k) | O(k) |
| BFS/DFS | O(V+E) | O(V) |
| Dijkstra (heap) | O((V+E) log V) | O(V) |
| Bellman-Ford | O(V·E) | O(V) |
| Floyd-Warshall | O(V³) | O(V²) |
| Kruskal/Prim | O(E log E) | O(V) |
| Topo Sort | O(V+E) | O(V) |
| Union-Find | ~O(1) | O(n) |
| Sieve | O(n log log n) | O(n) |
| GCD | O(log min) | O(1) |
| Fast power | O(log b) | O(1) |
| KMP | O(n+m) | O(m) |

## 10. 🔥 Constraint → complexity (read constraints FIRST)
About 10⁸ ops/sec in C++, ~10⁷ in Python.

| n | Target | Approach |
|---|---|---|
| ≤ 10–12 | O(n!), O(n·2ⁿ) | Permutations, backtracking |
| ≤ 20–25 | O(2ⁿ) | Subsets, bitmask DP |
| ≤ 100 | O(n³) | Floyd, 3D DP |
| ≤ 1,000–5,000 | O(n²) | 2D DP |
| ≤ 10⁵–10⁶ | O(n log n) / O(n) | Sort, heap, binary search, two pointers, sliding window, hashmap, prefix sums |
| ≤ 10⁹–10¹⁸ | O(log n), O(√n), O(1) | Binary search on answer, math, fast power |

## 11. Optimisation tricks
| Slow | Try | Result |
|---|---|---|
| O(n²) pair search | Hashmap/Set | O(n) |
| O(n²) on sorted | Two pointers | O(n) |
| O(n·k) window | Sliding window | O(n) |
| Repeated range sums | Prefix sums | O(1)/query |
| Linear search sorted | Binary search | O(log n) |
| Min-max / max-min | Binary search on answer | O(n log range) |
| Exponential recursion w/ repeats | Memo/DP | Polynomial |
| Repeated min/max | Heap | O(log n) |
| Top K | Heap size k | O(n log k) |
| Next greater/smaller | Monotonic stack | O(n) |
| Repeated `in list` | set | O(1) |
| String concat loop | join | O(n) |
| Merging groups | Union-Find | ~O(1) |

## 12. Common mistakes
1. Forgetting the recursion stack in space
2. Hidden O(n) inside loops (`in list`, `pop(0)`, slicing, `s += c`, `min()`)
3. Calling amortized O(n) patterns O(n²)
4. Forgetting that sorting adds O(n log n)
5. Writing O(n) for two different inputs
6. Not saying "O(1) average" for hashmaps

## 13. How to state it in interviews
"O(n log n) time due to the sort, O(n) scan after; O(1) extra space." Always give time AND space, the dominant term, and avg vs worst case.

## 🎯 Practice plan
- 3 days: analyse 5 snippets per day before checking answers
- On every solved problem: write time/space as a comment and verify it against constraints
- Drill: predict the target complexity and pattern from constraints alone (Section 10)
