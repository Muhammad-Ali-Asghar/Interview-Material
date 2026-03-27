type: Atomic_Note
tags: [dsa, data-structures, algorithms, interview-prep, big-o, patterns]
links: ["[[20260316_Software_Engineering_Knowledge_Map]]", "[[Index_Interview_Prep]]"]

# DSA Interview Core Patterns (Cheatsheet)

> Context: What are the absolute core Data Structures, Algorithms, and problem-solving patterns required for technical interviews?

From the perspective of **Richard Feynman** (who advocated for intuitive understanding over rote memorization), passing a DSA interview is rarely about inventing a novel algorithm on the spot. It is almost entirely about recognizing **Patterns**.

If you memorize the *signals* that a problem gives off, you instantly know which data structure to apply. Here is the high-yield breakdown.

---

## 1. Big-O Complexity (The Universal Language)

Big-O measures how time or memory requirements scale as the input size ($N$) grows to infinity.

- **$O(1)$ Constant:** Finding a key in a Hash Map. It takes 1 step whether there are 10 items or 10 billion items.
- **$O(\log N)$ Logarithmic:** Binary Search. Every step cuts the remaining work exactly in half. (Extremely fast).
- **$O(N)$ Linear:** A simple `for` loop scanning an array once.
- **$O(N \log N)$ Linearithmic:** The absolute fastest possible time for sorting a random array (Merge Sort, Quick Sort).
- **$O(N^2)$ Quadratic:** A nested `for` loop (checking every item against every other item). Usually a sign your code is too slow and will fail the interview if $N$ is large.

---

## 2. Core Data Structures (The Tools)

### A. Arrays & Strings (Contiguous Memory)
- **Strengths:** $O(1)$ read access if you know the index.
- **Weaknesses:** $O(N)$ to insert or delete in the middle (because every element after it must physically shift in memory).
- **Interview Signals:** "Find the longest substring", "Find two numbers that add up to target."

### B. Linked Lists (Scattered Pointers)
- **Strengths:** $O(1)$ insertion/deletion at the head or tail.
- **Weaknesses:** $O(N)$ to read the 500th element (you have to traverse pointers 1 through 499 first).
- **Interview Signals:** "Reverse a list", "Find the middle element", "Detect a cycle."

### C. Hash Maps / Dictionaries (The Ultimate Cheat Code)
- **Strengths:** $O(1)$ average time for lookups, inserts, and deletes.
- **Weaknesses:** Uses extra memory. Can suffer from "collisions" under the hood.
- **Interview Signals:** "Find the first non-repeating character", "Count the frequencies", "Check if an item exists instantly." *(If you are stuck on an array problem, the answer is almost always to throw a Hash Map at it to speed it up).*

### D. Stacks & Queues (The Order Enforcers)
- **Stacks (LIFO):** Last In, First Out (like a stack of plates). Use them for matching parentheses, undo/redo features, or Depth-First Search (DFS).
- **Queues (FIFO):** First In, First Out (like a line at the grocery store). Use them for message brokers, scheduling, or Breadth-First Search (BFS).

### E. Trees & Graphs (Relationships)
- **Binary Trees:** A hierarchy where each node has up to 2 children.
- **Binary Search Tree (BST):** Left child is always smaller, Right child is always larger. Provides $O(\log N)$ searches.
- **Graphs:** Nodes connected by edges (like Facebook friends or city maps).

---

## 3. The Core Algorithmic Patterns (The Secret Sauce)

Interviewers recycle the exact same 6 patterns. Memorize the triggers.

### Pattern 1: Two Pointers
- **The Signal:** Dealing with a *sorted* array or a Linked List, and you need to find a target sum, or check for palindromes.
- **The Mechanic:** Put a pointer `left` at index 0, and `right` at the end. Move them towards the center based on a condition (e.g., if the sum is too big, move `right` leftwards).

### Pattern 2: Sliding Window
- **The Signal:** You are asked to find the "longest/shortest subarray", "maximum sum of K contiguous elements", or "longest substring without repeating characters".
- **The Mechanic:** Create a window from index 0 to `K`. Slide the window to the right by adding the new element and subtracting the old element that fell out of the back of the window. Converts $O(N^2)$ to $O(N)$.

### Pattern 3: Fast & Slow Pointers (Tortoise and Hare)
- **The Signal:** You are asked to find the middle of a Linked List, or check if a Linked List has a cycle (an infinite loop).
- **The Mechanic:** Pointer A moves 1 step. Pointer B moves 2 steps. If there is a cycle, B will eventually lap A and they will land on the exact same node. If B hits `null`, there is no cycle.

### Pattern 4: Depth-First Search (DFS) vs Breadth-First Search (BFS)
- **The Signal:** Any problem involving a Tree, Matrix, or Graph ("Find the shortest path out of a maze", "Count the number of islands").
- **DFS (The Deep Dive):** Go as deep as physically possible down one branch until you hit a dead end, then backtrack. (Uses Recursion or a Stack).
- **BFS (The Ripple Effect):** Explore all immediate neighbors first before moving deeper. (Uses a Queue). *Rule of thumb: If asked for the "shortest path", always use BFS.*

### Pattern 5: Top K Elements (Priority Queue / Heap)
- **The Signal:** "Find the top 3 largest numbers", "Find the Kth smallest element", "Find the 5 most frequent words".
- **The Mechanic:** Do not sort the whole array! That takes $O(N \log N)$. Instead, push elements into a Min-Heap of size K. The heap automatically keeps the largest elements at the top in $O(N \log K)$ time.

### Pattern 6: Dynamic Programming (DP)
- **The Signal:** The problem asks for the "maximum/minimum/longest" of something, and it involves making choices that overlap with previous choices (e.g., "Fibonacci", "Knapsack problem", "Ways to climb stairs").
- **The Mechanic:** Recursion + Memoization. If you solve a sub-problem, save the answer in an array/hashmap. The next time you encounter that exact sub-problem, return the saved answer instantly instead of recalculating it. Converts $O(2^N)$ explosive growth into a fast $O(N)$.