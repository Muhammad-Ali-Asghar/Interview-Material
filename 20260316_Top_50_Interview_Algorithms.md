type: Structure_Note
tags: [dsa, interview-prep, leetcode, algorithms]
links: ["[[20260316_DSA_Interview_Core_Patterns]]", "[[Index_Interview_Prep]]"]

# Top 50 DSA Interview Problems (Syllabus)

> Context: The 50 most frequently asked algorithmic problems in technical interviews (often derived from the "Blind 75" or "NeetCode 150"), grouped by their foundational pattern.

From the perspective of **Gayle Laakmann McDowell** (author of *Cracking the Coding Interview*), mastering these 50 specific algorithms/problems will cover roughly 80% of the variations you will see in a top-tier tech interview. 

Instead of memorizing code, memorize the *Time Complexity* and the *Mechanical Trick* for each.

## 1. Arrays & Hashing
| Algorithm / Problem | The Mechanical Trick | Time | Space |
| :--- | :--- | :--- | :--- |
| **1. Two Sum** | Use a HashMap to store `(Target - Current Number)` as you iterate. | $O(N)$ | $O(N)$ |
| **2. Contains Duplicate** | Insert items into a HashSet. If size < array length, duplicates exist. | $O(N)$ | $O(N)$ |
| **3. Valid Anagram** | Build a frequency map (or size 26 array) for both strings and compare. | $O(N)$ | $O(1)$ |
| **4. Group Anagrams** | Sort each string to use as a HashMap key, append original to the value list. | $O(N \cdot K \log K)$ | $O(N \cdot K)$ |
| **5. Top K Frequent Elements** | Frequency Map + Min-Heap of size K (or Bucket Sort). | $O(N \log K)$ | $O(N)$ |
| **6. Product of Array Except Self** | Calculate prefix products left-to-right, then suffix products right-to-left. | $O(N)$ | $O(1)$ |
| **7. Longest Consecutive Sequence**| Throw in a HashSet. Only start counting if `num - 1` is NOT in the set. | $O(N)$ | $O(N)$ |

## 2. Two Pointers
| Algorithm / Problem | The Mechanical Trick | Time | Space |
| :--- | :--- | :--- | :--- |
| **8. Valid Palindrome** | Left pointer at start, right at end. Skip non-alphanumeric. Compare. | $O(N)$ | $O(1)$ |
| **9. 3Sum** | Sort array. Iterate `i`. Use Two Pointers (`L`, `R`) for the remaining sum. | $O(N^2)$ | $O(1)$ |
| **10. Container With Most Water** | Pointers at edges. Calculate area. Move the pointer pointing to the shorter line. | $O(N)$ | $O(1)$ |
| **11. Trapping Rain Water** | Keep track of `max_left` and `max_right` heights while moving pointers inward. | $O(N)$ | $O(1)$ |

## 3. Sliding Window
| Algorithm / Problem | The Mechanical Trick | Time | Space |
| :--- | :--- | :--- | :--- |
| **12. Best Time to Buy/Sell Stock**| Track `min_price` seen so far. Compare `current_price - min_price` to max profit. | $O(N)$ | $O(1)$ |
| **13. Longest Substring w/o Repeats**| Expand right pointer. If duplicate found, shrink left pointer until it's gone. | $O(N)$ | $O(N)$ |
| **14. Longest Repeating Char Replace**| Track counts of chars in window. `WindowSize - max_char_count <= K`. | $O(N)$ | $O(26)$ |
| **15. Minimum Window Substring** | Expand right to satisfy target chars. Shrink left to find minimum length. | $O(N)$ | $O(N)$ |

## 4. Linked Lists
| Algorithm / Problem | The Mechanical Trick | Time | Space |
| :--- | :--- | :--- | :--- |
| **16. Reverse Linked List** | Track `prev`, `curr`, `next`. `curr.next = prev`, shift all by one. | $O(N)$ | $O(1)$ |
| **17. Merge Two Sorted Lists** | Dummy node. Compare heads of both, append smaller, move pointer. | $O(N)$ | $O(1)$ |
| **18. Linked List Cycle** | Tortoise & Hare. Fast moves 2, Slow moves 1. Do they meet? | $O(N)$ | $O(1)$ |
| **19. Reorder List** | Find middle, reverse second half, merge first and second halves alternately. | $O(N)$ | $O(1)$ |
| **20. Remove Nth Node From End** | Move fast pointer N steps ahead. Move both until fast hits end. Remove slow.next. | $O(N)$ | $O(1)$ |
| **21. Merge K Sorted Lists** | Put all list heads into a Min-Heap. Pop smallest, push its `next` node. | $O(N \log K)$ | $O(K)$ |

## 5. Trees (DFS/BFS)
| Algorithm / Problem | The Mechanical Trick | Time | Space |
| :--- | :--- | :--- | :--- |
| **22. Invert Binary Tree** | DFS. Swap `node.left` and `node.right`, recurse down. | $O(N)$ | $O(H)$ |
| **23. Maximum Depth of Tree** | DFS `1 + max(depth(left), depth(right))`. | $O(N)$ | $O(H)$ |
| **24. Same Tree** | DFS. `p.val == q.val` AND recurse left AND recurse right. | $O(N)$ | $O(H)$ |
| **25. Subtree of Another Tree** | Iterate through main tree. If nodes match, run `Same Tree` logic. | $O(N \cdot M)$ | $O(H)$ |
| **26. Lowest Common Ancestor** | (In BST): If `p` & `q` are smaller, go left. If bigger, go right. Else, found it. | $O(\log N)$ | $O(1)$ |
| **27. Binary Tree Level Order Traversal**| BFS using a Queue. Iterate by current queue length to group levels. | $O(N)$ | $O(N)$ |
| **28. Validate Binary Search Tree** | DFS passing down `min` and `max` valid boundaries for each node. | $O(N)$ | $O(H)$ |
| **29. Kth Smallest in BST** | In-order traversal (Left, Node, Right) visits BST in sorted order. | $O(N)$ | $O(H)$ |
| **30. Serialize/Deserialize Tree** | Pre-order traversal with a special character (e.g., "N") for nulls. | $O(N)$ | $O(N)$ |

## 6. Graphs & Matrices
| Algorithm / Problem | The Mechanical Trick | Time | Space |
| :--- | :--- | :--- | :--- |
| **31. Number of Islands** | Iterate grid. On '1', increment count and run DFS to sink connected '1's to '0's. | $O(R \cdot C)$ | $O(R \cdot C)$ |
| **32. Clone Graph** | DFS + HashMap to map original nodes to their new cloned nodes. | $O(V + E)$ | $O(V)$ |
| **33. Pacific Atlantic Water Flow** | Run DFS backwards from both oceans. Find intersection of reachable cells. | $O(R \cdot C)$ | $O(R \cdot C)$ |
| **34. Course Schedule** | Topological Sort (Detect Cycle). Use an array to track node visit states. | $O(V + E)$ | $O(V + E)$|
| **35. Graph Valid Tree** | Union-Find or DFS. Must have exactly `N-1` edges and no cycles. | $O(V + E)$ | $O(V)$ |

## 7. 1D Dynamic Programming
| Algorithm / Problem | The Mechanical Trick | Time | Space |
| :--- | :--- | :--- | :--- |
| **36. Climbing Stairs** | Fibonacci sequence. `dp[i] = dp[i-1] + dp[i-2]`. | $O(N)$ | $O(1)$ |
| **37. House Robber** | `dp[i] = max(dp[i-1], dp[i-2] + nums[i])`. | $O(N)$ | $O(1)$ |
| **38. Coin Change** | `dp[amount] = min(dp[amount], 1 + dp[amount - coin])`. | $O(A \cdot C)$ | $O(A)$ |
| **39. Longest Increasing Subsequence**| `dp[i]` = max length ending at `i`. Nested loop checking smaller previous items. | $O(N^2)$ | $O(N)$ |
| **40. Word Break** | Iterate string. Check if substring is in dict and previous part is breakable. | $O(N^3)$ | $O(N)$ |

## 8. 2D Dynamic Programming
| Algorithm / Problem | The Mechanical Trick | Time | Space |
| :--- | :--- | :--- | :--- |
| **41. Unique Paths** | `dp[r][c] = dp[r-1][c] + dp[r][c-1]`. Start from target backwards. | $O(R \cdot C)$ | $O(R)$ |
| **42. Longest Common Subsequence** | 2D matrix. If match: `1 + diag`. Else: `max(left, top)`. | $O(N \cdot M)$ | $O(N \cdot M)$|

## 9. Intervals
| Algorithm / Problem | The Mechanical Trick | Time | Space |
| :--- | :--- | :--- | :--- |
| **43. Merge Intervals** | Sort by start time. If current start <= previous end, merge them. | $O(N \log N)$| $O(N)$ |
| **44. Insert Interval** | Iterate. Push non-overlapping. Merge overlapping until clear, push rest. | $O(N)$ | $O(N)$ |
| **45. Non-overlapping Intervals** | Sort by *end* time. Count how many overlap with current valid end time. | $O(N \log N)$| $O(1)$ |

## 10. Math & Bit Manipulation
| Algorithm / Problem | The Mechanical Trick | Time | Space |
| :--- | :--- | :--- | :--- |
| **46. Missing Number** | Sum of `1..N` (using $N(N+1)/2$) minus the sum of the array. Or XOR all. | $O(N)$ | $O(1)$ |
| **47. Reverse Integer** | `rev = rev * 10 + pop`. Check for 32-bit overflow before multiplying. | $O(\log x)$ | $O(1)$ |
| **48. Number of 1 Bits** | `n = n & (n - 1)` clears the lowest 1-bit. Count how many times it runs. | $O(1)$ | $O(1)$ |
| **49. Counting Bits** | Loop 1 to N, `dp[i] = dp[i >> 1] + (i % 2)`. | $O(N)$ | $O(N)$ |
| **50. Single Number** | XOR all numbers together. The duplicates cancel out to 0, leaving the single. | $O(N)$ | $O(1)$ |