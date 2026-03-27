type: Atomic_Note
tags: [dsa, algorithms, interview-prep, sorting, searching, graphs]
links: ["[[20260316_DSA_Interview_Core_Patterns]]", "[[Index_Interview_Prep]]"]

# The 10 Essential Algorithms (DSA Cheatsheet)

> Context: What are the foundational algorithms taught in a standard Computer Science DSA course, how do they work mechanically, and what is their time/space complexity?

From the perspective of **Donald Knuth** and classic CS pedagogy, algorithms are categorized by their approach to problem-solving (e.g., Divide & Conquer, Greedy, Dynamic Programming). 

Here are the 10 core algorithms that form the foundation of technical interviews and computer science degrees.

---

## 1. Searching Algorithms

### A. Binary Search
- **How it works:** Requires a strictly *sorted* array. You check the middle element. If the target is smaller, you discard the right half of the array. If the target is larger, you discard the left half. Repeat until found.
- **Time Complexity:** $O(\log N)$
- **Space Complexity:** $O(1)$ (iterative) or $O(\log N)$ (recursive stack).
- **Use Case:** Finding a word in a dictionary, finding the first bad version of a software release.

---

## 2. Sorting Algorithms (The Big Three)

### A. Merge Sort (Divide & Conquer)
- **How it works:** Recursively split the array in half until you have $N$ arrays of size 1. Then, repeatedly merge the small arrays back together in sorted order.
- **Time Complexity:** $O(N \log N)$ strictly in all cases (Best, Worst, Average).
- **Space Complexity:** $O(N)$. It requires creating temporary arrays to hold the merged data.
- **Use Case:** When stable sorting is required (preserving the original order of equal elements) and memory is not an issue.

### B. Quick Sort (Divide & Conquer)
- **How it works:** Pick a "pivot" element. Move all numbers smaller than the pivot to its left, and all numbers larger to its right. Recursively apply this to the left and right halves.
- **Time Complexity:** $O(N \log N)$ average, but $O(N^2)$ worst-case (if you consistently pick the worst pivot, like picking the highest number in an already sorted array).
- **Space Complexity:** $O(\log N)$ for the recursive call stack (it sorts *in-place*).
- **Use Case:** The default sorting algorithm in most languages (like V8 JavaScript's `Array.sort()`) because its in-place memory usage and caching efficiency make it blazingly fast in the real world.

### C. Heap Sort
- **How it works:** Build a Max-Heap from the array. Repeatedly extract the root (the largest number), swap it to the end of the array, and "heapify" the remaining elements.
- **Time Complexity:** $O(N \log N)$ guaranteed.
- **Space Complexity:** $O(1)$.
- **Use Case:** When you need guaranteed $O(N \log N)$ performance but cannot afford the $O(N)$ memory footprint of Merge Sort (e.g., embedded systems).

---

## 3. Graph Traversal Algorithms

### A. Depth-First Search (DFS)
- **How it works:** Start at the root. Go as deep as physically possible down a single path. When you hit a dead end (a leaf node or a visited node), you backtrack up one step and try the next path.
- **Time Complexity:** $O(V + E)$ (Vertices + Edges).
- **Space Complexity:** $O(V)$ for the call stack or manual Stack.
- **Use Case:** Finding a path through a maze, topological sorting, cycle detection.

### B. Breadth-First Search (BFS)
- **How it works:** Start at the root. Explore all immediate neighbors (Level 1). Then explore all of their neighbors (Level 2). It expands outwards like a ripple in a pond.
- **Time Complexity:** $O(V + E)$.
- **Space Complexity:** $O(V)$ for the Queue holding the nodes to visit.
- **Use Case:** Finding the *shortest path* in an unweighted graph (e.g., minimum degrees of separation on LinkedIn).

---

## 4. Shortest Path Algorithms (Weighted Graphs)

### A. Dijkstra's Algorithm (Greedy)
- **How it works:** Finds the shortest path from a starting node to all other nodes. It keeps a priority queue of unvisited nodes, always choosing the node with the current lowest total cost from the start, and updates the distances to its neighbors.
- **Time Complexity:** $O(E \log V)$ (if using a Min-Heap/Priority Queue).
- **Limitation:** It completely breaks if the graph has *negative* weight edges.
- **Use Case:** GPS navigation routing, network routing protocols (OSPF).

### B. Bellman-Ford Algorithm (Dynamic Programming)
- **How it works:** Similar goal to Dijkstra, but it iteratively relaxes all edges $V-1$ times. 
- **Time Complexity:** $O(V \times E)$ (Much slower than Dijkstra).
- **The Superpower:** It works perfectly with negative weights, and can detect if a graph has a "Negative Weight Cycle" (an infinite loop of decreasing cost).
- **Use Case:** Financial arbitrage detection (finding currency exchange loops that yield infinite profit).

---

## 5. String Matching Algorithms

### A. Sliding Window (Rabin-Karp or KMP)
- **How it works:** Instead of checking every character manually ($O(N \times M)$), it calculates a mathematical hash of the search pattern. It then "slides" a window across the main text, rolling the hash incrementally in $O(1)$ time, comparing it to the target hash.
- **Time Complexity:** $O(N + M)$ average time.
- **Use Case:** Fast substring search, plagiarism detection.

---

## 6. The Classic Dynamic Programming Algorithm

### A. 0/1 Knapsack Problem
- **How it works:** You have a bag holding $W$ weight, and items with varying values and weights. You want to maximize value. It uses a 2D matrix to build up the optimal solution item-by-item, deciding at each step: *"Is the total value better if I include this item, or exclude it?"*
- **Time Complexity:** $O(N \times W)$ (Pseudo-polynomial).
- **Use Case:** Resource allocation, cutting stock problems, investment portfolio optimization.