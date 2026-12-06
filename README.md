# 🧠 LeetCode & DSA Solutions in C++

> My daily problem-solving log: 178 unique LeetCode problems plus classic DSA and GeeksforGeeks problems, all in modern C++.

![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![LeetCode](https://img.shields.io/badge/LeetCode-FFA116?style=for-the-badge&logo=leetcode&logoColor=black)
![Problems](https://img.shields.io/badge/LeetCode%20problems-178-blue?style=for-the-badge)

## 📌 About

This repository is where I practise data structures and algorithms consistently, covering the **NeetCode roadmap**, **LeetCode's Problem of the Day**, the **Blind 75**, and topic-wise sheets (binary search, trees, graphs, DP, backtracking, stacks, and more). It has 215 solution files and 102 commits.

Most files start with the full problem statement in a comment block, followed by the solution. Several include more than one approach, for example a brute-force version followed by an optimised one.

## 📊 At a glance

| Difficulty | Unique LeetCode problems |
|---|---:|
| 🟢 Easy | 26 |
| 🟡 Medium | 116 |
| 🔴 Hard | 36 |
| **Total** | **178** |

The counts come from the LeetCode problem numbers in the file names. Files named by topic (e.g. `Aggressive Cows.cpp`, `krushakls.cpp`) are counted separately below.

**Topics covered:** arrays & hashing · two pointers · sliding window · stacks & monotonic stacks · binary search · linked lists · trees & BSTs · heaps / priority queues · graphs (BFS, DFS, topological sort, shortest paths, Kruskal's MST, Union-Find by rank/size) · dynamic programming (knapsack, interval, bitmask) · backtracking · bit manipulation · design problems (LRU / LFU cache, time-based key-value store).

## 🗂️ Repository structure

```
leetcode/
├── neetcode/       # NeetCode roadmap problems
├── potd/           # LeetCode Problem of the Day
├── a/              # Topic-wise DSA sheet (+ blind 75/)
├── backtracking/   # Backtracking problems
├── microsoft/      # Microsoft-tagged interview problems
├── LLD/            # Small low-level-design exercise (copy-paste system)
└── *.cpp           # Miscellaneous problems & algorithm templates
```

## 📚 Problem index

### NeetCode roadmap practice — `neetcode`

| # | Problem | Difficulty | Solution |
|---:|---|---|---|
| 3 | [Longest Substring Without Repeating Characters](https://leetcode.com/problems/longest-substring-without-repeating-characters/) | 🟡 Medium | [`lt3.cpp`](neetcode/lt3.cpp) |
| 7 | [Reverse Integer](https://leetcode.com/problems/reverse-integer/) | 🟡 Medium | [`lt7.cpp`](neetcode/lt7.cpp) |
| 11 | [Container With Most Water](https://leetcode.com/problems/container-with-most-water/) | 🟡 Medium | [`lt11.cpp`](neetcode/lt11.cpp) |
| 15 | [3Sum](https://leetcode.com/problems/3sum/) | 🟡 Medium | [`lt15.cpp`](neetcode/lt15.cpp) |
| 17 | [Letter Combinations of a Phone Number](https://leetcode.com/problems/letter-combinations-of-a-phone-number/) | 🟡 Medium | [`lt17.cpp`](neetcode/lt17.cpp) |
| 22 | [Generate Parentheses](https://leetcode.com/problems/generate-parentheses/) | 🟡 Medium | [`lt22.cpp`](neetcode/lt22.cpp) |
| 23 | [Merge k Sorted Lists](https://leetcode.com/problems/merge-k-sorted-lists/) | 🔴 Hard | [`lt23.cpp`](neetcode/lt23.cpp) |
| 25 | [Reverse Nodes in k-Group](https://leetcode.com/problems/reverse-nodes-in-k-group/) | 🔴 Hard | [`lt25.cpp`](neetcode/lt25.cpp) |
| 33 | [Search in Rotated Sorted Array](https://leetcode.com/problems/search-in-rotated-sorted-array/) | 🟡 Medium | [`lt33.cpp`](neetcode/lt33.cpp) |
| 36 | [Valid Sudoku](https://leetcode.com/problems/valid-sudoku/) | 🟡 Medium | [`lt36.cpp`](neetcode/lt36.cpp) |
| 39 | [Combination Sum](https://leetcode.com/problems/combination-sum/) | 🟡 Medium | [`lt39.cpp`](neetcode/lt39.cpp) |
| 51 | [N-Queens](https://leetcode.com/problems/n-queens/) | 🔴 Hard | [`lt51.cpp`](neetcode/lt51.cpp) |
| 53 | [Maximum Subarray](https://leetcode.com/problems/maximum-subarray/) | 🟡 Medium | [`lt53.cpp`](neetcode/lt53.cpp) |
| 54 | [Spiral Matrix](https://leetcode.com/problems/spiral-matrix/) | 🟡 Medium | [`lt54.cpp`](neetcode/lt54.cpp) |
| 55 | [Jump Game](https://leetcode.com/problems/jump-game/) | 🟡 Medium | [`lt55.cpp`](neetcode/lt55.cpp) |
| 56 | [Merge Intervals](https://leetcode.com/problems/merge-intervals/) | 🟡 Medium | [`lt56.cpp`](neetcode/lt56.cpp) |
| 57 | [Insert Interval](https://leetcode.com/problems/insert-interval/) | 🟡 Medium | [`lt57.cpp`](neetcode/lt57.cpp) |
| 62 | [Unique Paths](https://leetcode.com/problems/unique-paths/) | 🟡 Medium | [`lt62.cpp`](neetcode/lt62.cpp) |
| 66 | [Plus One](https://leetcode.com/problems/plus-one/) | 🟢 Easy | [`lt66.cpp`](neetcode/lt66.cpp) |
| 70 | [Climbing Stairs](https://leetcode.com/problems/climbing-stairs/) | 🟢 Easy | [`lt70.cpp`](neetcode/lt70.cpp) |
| 72 | [Edit Distance](https://leetcode.com/problems/edit-distance/) | 🟡 Medium | [`lt72.cpp`](neetcode/lt72.cpp) |
| 76 | [Minimum Window Substring](https://leetcode.com/problems/minimum-window-substring/) | 🔴 Hard | [`lt76.cpp`](neetcode/lt76.cpp) |
| 90 | [Subsets II](https://leetcode.com/problems/subsets-ii/) | 🟡 Medium | [`lt90.cpp`](neetcode/lt90.cpp) |
| 91 | [Decode Ways](https://leetcode.com/problems/decode-ways/) | 🟡 Medium | [`lt91.cpp`](neetcode/lt91.cpp) |
| 97 | [Interleaving String](https://leetcode.com/problems/interleaving-string/) | 🟡 Medium | [`lt97.cpp`](neetcode/lt97.cpp) |
| 98 | [Validate Binary Search Tree](https://leetcode.com/problems/validate-binary-search-tree/) | 🟡 Medium | [`lt98.cpp`](neetcode/lt98.cpp) |
| 105 | [Construct Binary Tree from Preorder and Inorder Traversal](https://leetcode.com/problems/construct-binary-tree-from-preorder-and-inorder-traversal/) | 🟡 Medium | [`lt105.cpp`](neetcode/lt105.cpp) |
| 125 | [Valid Palindrome](https://leetcode.com/problems/valid-palindrome/) | 🟢 Easy | [`lt125.cpp`](neetcode/lt125.cpp) |
| 133 | [Clone Graph](https://leetcode.com/problems/clone-graph/) | 🟡 Medium | [`lt133.cpp`](neetcode/lt133.cpp) |
| 139 | [Word Break](https://leetcode.com/problems/word-break/) | 🟡 Medium | [`lt139.cpp`](neetcode/lt139.cpp) |
| 152 | [Maximum Product Subarray](https://leetcode.com/problems/maximum-product-subarray/) | 🟡 Medium | [`lt152.cpp`](neetcode/lt152.cpp) |
| 155 | [Min Stack](https://leetcode.com/problems/min-stack/) | 🟡 Medium | [`lt155.cpp`](neetcode/lt155.cpp) |
| 355 | [Design Twitter](https://leetcode.com/problems/design-twitter/) | 🟡 Medium | [`lt355.cpp`](neetcode/lt355.cpp) |
| 371 | [Sum of Two Integers](https://leetcode.com/problems/sum-of-two-integers/) | 🟡 Medium | [`lt371.cpp`](neetcode/lt371.cpp) |
| 417 | [Pacific Atlantic Water Flow](https://leetcode.com/problems/pacific-atlantic-water-flow/) | 🟡 Medium | [`lt417.cpp`](neetcode/lt417.cpp) |
| 518 | [Coin Change II](https://leetcode.com/problems/coin-change-ii/) | 🟡 Medium | [`lt518.cpp`](neetcode/lt518.cpp) |
| 543 | [Diameter of Binary Tree](https://leetcode.com/problems/diameter-of-binary-tree/) | 🟢 Easy | [`lt543.cpp`](neetcode/lt543.cpp) |
| 567 | [Permutation in String](https://leetcode.com/problems/permutation-in-string/) | 🟡 Medium | [`lt567.cpp`](neetcode/lt567.cpp) |
| 572 | [Subtree of Another Tree](https://leetcode.com/problems/subtree-of-another-tree/) | 🟢 Easy | [`lt572.cpp`](neetcode/lt572.cpp) |
| 647 | [Palindromic Substrings](https://leetcode.com/problems/palindromic-substrings/) | 🟡 Medium | [`lt647.cpp`](neetcode/lt647.cpp) |
| 778 | [Swim in Rising Water](https://leetcode.com/problems/swim-in-rising-water/) | 🔴 Hard | [`lt778.cpp`](neetcode/lt778.cpp) |
| 853 | [Car Fleet](https://leetcode.com/problems/car-fleet/) | 🟡 Medium | [`lt853.cpp`](neetcode/lt853.cpp) |
| 973 | [K Closest Points to Origin](https://leetcode.com/problems/k-closest-points-to-origin/) | 🟡 Medium | [`lt973.cpp`](neetcode/lt973.cpp) |
| 981 | [Time Based Key-Value Store](https://leetcode.com/problems/time-based-key-value-store/) | 🟡 Medium | [`lt981.cpp`](neetcode/lt981.cpp) |
| 994 | [Rotting Oranges](https://leetcode.com/problems/rotting-oranges/) | 🟡 Medium | [`lt994.cpp`](neetcode/lt994.cpp) |
| 1046 | [Last Stone Weight](https://leetcode.com/problems/last-stone-weight/) | 🟢 Easy | [`lt1046.cpp`](neetcode/lt1046.cpp) |
| 1448 | [Count Good Nodes in Binary Tree](https://leetcode.com/problems/count-good-nodes-in-binary-tree/) | 🟡 Medium | [`lt1448.cpp`](neetcode/lt1448.cpp) |
| 1851 | [Minimum Interval to Include Each Query](https://leetcode.com/problems/minimum-interval-to-include-each-query/) | 🔴 Hard | [`lt1851.cpp`](neetcode/lt1851.cpp) |
| 1899 | [Merge Triplets to Form Target Triplet](https://leetcode.com/problems/merge-triplets-to-form-target-triplet/) | 🟡 Medium | [`lt1899.cpp`](neetcode/lt1899.cpp) |
| 2013 | [Detect Squares](https://leetcode.com/problems/detect-squares/) | 🟡 Medium | [`lt2013.cpp`](neetcode/lt2013.cpp) |

### LeetCode Problem of the Day — `potd`

| # | Problem | Difficulty | Solution |
|---:|---|---|---|
| 835 | [Image Overlap](https://leetcode.com/problems/image-overlap/) | 🟡 Medium | [`lt835.cpp`](potd/lt835.cpp) |
| 836 | [Rectangle Overlap](https://leetcode.com/problems/rectangle-overlap/) | 🟢 Easy | [`lt836.cpp`](potd/lt836.cpp) |
| 940 | [Distinct Subsequences II](https://leetcode.com/problems/distinct-subsequences-ii/) | 🔴 Hard | [`lt940.cpp`](potd/lt940.cpp) |
| 1406 | [Stone Game III](https://leetcode.com/problems/stone-game-iii/) | 🔴 Hard | [`lt1406.cpp`](potd/lt1406.cpp) |
| 1464 | [Maximum Product of Two Elements in an Array](https://leetcode.com/problems/maximum-product-of-two-elements-in-an-array/) | 🟢 Easy | [`lt1464.cpp`](potd/lt1464.cpp) |
| 1477 | [Find Two Non-overlapping Sub-arrays Each With Target Sum](https://leetcode.com/problems/find-two-non-overlapping-sub-arrays-each-with-target-sum/) | 🟡 Medium | [`lt1477.cpp`](potd/lt1477.cpp) |
| 1614 | [Maximum Nesting Depth of the Parentheses](https://leetcode.com/problems/maximum-nesting-depth-of-the-parentheses/) | 🟢 Easy | [`lt1614.cpp`](potd/lt1614.cpp) |
| 1621 | [Number of Sets of K Non-Overlapping Line Segments](https://leetcode.com/problems/number-of-sets-of-k-non-overlapping-line-segments/) | 🟡 Medium | [`lt1621.cpp`](potd/lt1621.cpp) |
| 2089 | [Find Target Indices After Sorting Array](https://leetcode.com/problems/find-target-indices-after-sorting-array/) | 🟢 Easy | [`lt2089.cpp`](potd/lt2089.cpp) |
| 2265 | [Count Nodes Equal to Average of Subtree](https://leetcode.com/problems/count-nodes-equal-to-average-of-subtree/) | 🟡 Medium | [`lt2265.cpp`](potd/lt2265.cpp) |
| 2333 | [Minimum Sum of Squared Difference](https://leetcode.com/problems/minimum-sum-of-squared-difference/) | 🟡 Medium | [`lt2333.cpp`](potd/lt2333.cpp) |
| 2409 | [Count Days Spent Together](https://leetcode.com/problems/count-days-spent-together/) | 🟢 Easy | [`lt2409.cpp`](potd/lt2409.cpp) |
| 2472 | [Maximum Number of Non-overlapping Palindrome Substrings](https://leetcode.com/problems/maximum-number-of-non-overlapping-palindrome-substrings/) | 🔴 Hard | [`lt2472.cpp`](potd/lt2472.cpp) |
| 2897 | [Apply Operations on Array to Maximize Sum of Squares](https://leetcode.com/problems/apply-operations-on-array-to-maximize-sum-of-squares/) | 🔴 Hard | [`lt2897.cp`](potd/lt2897.cp) |
| 2904 | [Shortest and Lexicographically Smallest Beautiful String](https://leetcode.com/problems/shortest-and-lexicographically-smallest-beautiful-string/) | 🟡 Medium | [`lt2904.cpp`](potd/lt2904.cpp) |
| 2916 | [Subarrays Distinct Element Sum of Squares II](https://leetcode.com/problems/subarrays-distinct-element-sum-of-squares-ii/) | 🔴 Hard | [`lt2916.cpp`](potd/lt2916.cpp) |
| 2948 | [Make Lexicographically Smallest Array by Swapping Elements](https://leetcode.com/problems/make-lexicographically-smallest-array-by-swapping-elements/) | 🟡 Medium | [`lt2948.cpp`](potd/lt2948.cpp) |
| 3310 | [Remove Methods From Project](https://leetcode.com/problems/remove-methods-from-project/) | 🟡 Medium | [`lt3310.cpp`](potd/lt3310.cpp) |
| 3414 | [Maximum Score of Non-overlapping Intervals](https://leetcode.com/problems/maximum-score-of-non-overlapping-intervals/) | 🔴 Hard | [`lt3414.cpp`](potd/lt3414.cpp) |
| 3483 | [Unique 3-Digit Even Numbers](https://leetcode.com/problems/unique-3-digit-even-numbers/) | 🟢 Easy | [`lt3483.cpp`](potd/lt3483.cpp) |
| 3517 | [Smallest Palindromic Rearrangement I](https://leetcode.com/problems/smallest-palindromic-rearrangement-i/) | 🟡 Medium | [`lt3517.cpp`](potd/lt3517.cpp) |
| 3518 | [Smallest Palindromic Rearrangement II](https://leetcode.com/problems/smallest-palindromic-rearrangement-ii/) | 🔴 Hard | [`lt3518.cpp`](potd/lt3518.cpp) |
| 3551 | [Minimum Swaps to Sort by Digit Sum](https://leetcode.com/problems/minimum-swaps-to-sort-by-digit-sum/) | 🟡 Medium | [`lt3551.cpp`](potd/lt3551.cpp) |
| 3568 | [Minimum Moves to Clean the Classroom](https://leetcode.com/problems/minimum-moves-to-clean-the-classroom/) | 🟡 Medium | [`lt3568.cpp`](potd/lt3568.cpp) |
| 3644 | [Maximum K to Sort a Permutation](https://leetcode.com/problems/maximum-k-to-sort-a-permutation/) | 🟡 Medium | [`lt3644.cpp`](potd/lt3644.cpp) |
| 3718 | [Smallest Missing Multiple of K](https://leetcode.com/problems/smallest-missing-multiple-of-k/) | 🟢 Easy | [`lt3718.cpp`](potd/lt3718.cpp) |
| 3720 | [Lexicographically Smallest Permutation Greater Than Target](https://leetcode.com/problems/lexicographically-smallest-permutation-greater-than-target/) | 🟡 Medium | [`lt3720.cpp`](potd/lt3720.cpp) |
| 3727 | [Maximum Alternating Sum of Squares](https://leetcode.com/problems/maximum-alternating-sum-of-squares/) | 🟡 Medium | [`lt3727.cpp`](potd/lt3727.cpp) |
| 3863 | [Minimum Operations to Sort a String](https://leetcode.com/problems/minimum-operations-to-sort-a-string/) | 🟡 Medium | [`lt3863.cpp`](potd/lt3863.cpp) |
| 3870 | [Count Commas in Range](https://leetcode.com/problems/count-commas-in-range/) | 🟢 Easy | [`lt3870.cpp`](potd/lt3870.cpp) |
| 3871 | [Count Commas in Range II](https://leetcode.com/problems/count-commas-in-range-ii/) | 🟡 Medium | [`lt3871.cpp`](potd/lt3871.cpp) |
| 3875 | [Construct Uniform Parity Array I](https://leetcode.com/problems/construct-uniform-parity-array-i/) | 🟢 Easy | [`lt3875.cpp`](potd/lt3875.cpp) |
| 3876 | [Construct Uniform Parity Array II](https://leetcode.com/problems/construct-uniform-parity-array-ii/) | 🟡 Medium | [`lt3876.cpp`](potd/lt3876.cpp) |
| 3903 | [Smallest Stable Index I](https://leetcode.com/problems/smallest-stable-index-i/) | 🟢 Easy | [`lt3903.cpp`](potd/lt3903.cpp) |
| 3904 | [Smallest Stable Index II](https://leetcode.com/problems/smallest-stable-index-ii/) | 🟡 Medium | [`lt3904.cpp`](potd/lt3904.cpp) |
| 3942 | [Minimum Operations to Sort a Permutation](https://leetcode.com/problems/minimum-operations-to-sort-a-permutation/) | 🟡 Medium | [`lt3942.cpp`](potd/lt3942.cpp) |

### Topic-wise practice (DSA sheet) — `a`

| # | Problem | Difficulty | Solution |
|---:|---|---|---|
| 3 | [Longest Substring Without Repeating Characters](https://leetcode.com/problems/longest-substring-without-repeating-characters/) | 🟡 Medium | [`lt3.cpp`](a/lt3.cpp) |
| 4 | [Median of Two Sorted Arrays](https://leetcode.com/problems/median-of-two-sorted-arrays/) | 🔴 Hard | [`lt4.cpp`](a/lt4.cpp) |
| 20 | [Valid Parentheses](https://leetcode.com/problems/valid-parentheses/) | 🟢 Easy | [`lt20.cpp`](a/lt20.cpp) |
| 23 | [Merge k Sorted Lists](https://leetcode.com/problems/merge-k-sorted-lists/) | 🔴 Hard | [`lt23.cpp`](a/lt23.cpp) |
| 31 | [Next Permutation](https://leetcode.com/problems/next-permutation/) | 🟡 Medium | [`lt31.cpp`](a/lt31.cpp) |
| 42 | [Trapping Rain Water](https://leetcode.com/problems/trapping-rain-water/) | 🔴 Hard | [`lt42.cpp`](a/lt42.cpp) |
| 45 | [Jump Game II](https://leetcode.com/problems/jump-game-ii/) | 🟡 Medium | [`lt45.cpp`](a/lt45.cpp) |
| 49 | [Group Anagrams](https://leetcode.com/problems/group-anagrams/) | 🟡 Medium | [`lt49.cpp`](a/lt49.cpp) |
| 53 | [Maximum Subarray](https://leetcode.com/problems/maximum-subarray/) | 🟡 Medium | [`lt53.cpp`](a/lt53.cpp) |
| 56 | [Merge Intervals](https://leetcode.com/problems/merge-intervals/) | 🟡 Medium | [`lt56.cpp`](a/lt56.cpp) |
| 57 | [Insert Interval](https://leetcode.com/problems/insert-interval/) | 🟡 Medium | [`lt57.cpp`](a/lt57.cpp) |
| 62 | [Unique Paths](https://leetcode.com/problems/unique-paths/) | 🟡 Medium | [`lt62.cpp`](a/lt62.cpp) |
| 74 | [Search a 2D Matrix](https://leetcode.com/problems/search-a-2d-matrix/) | 🟡 Medium | [`lt74.cpp`](a/lt74.cpp) |
| 84 | [Largest Rectangle in Histogram](https://leetcode.com/problems/largest-rectangle-in-histogram/) | 🔴 Hard | [`lt84.cpp`](a/lt84.cpp) |
| 85 | [Maximal Rectangle](https://leetcode.com/problems/maximal-rectangle/) | 🔴 Hard | [`lt85.cpp`](a/lt85.cpp) |
| 103 | [Binary Tree Zigzag Level Order Traversal](https://leetcode.com/problems/binary-tree-zigzag-level-order-traversal/) | 🟡 Medium | [`lt103.cpp`](a/lt103.cpp) |
| 112 | [Path Sum](https://leetcode.com/problems/path-sum/) | 🟢 Easy | [`lt112.cpp`](a/lt112.cpp) |
| 113 | [Path Sum II](https://leetcode.com/problems/path-sum-ii/) | 🟡 Medium | [`lt113.cpp`](a/lt113.cpp) |
| 124 | [Binary Tree Maximum Path Sum](https://leetcode.com/problems/binary-tree-maximum-path-sum/) | 🔴 Hard | [`lt124.cpp`](a/lt124.cpp) |
| 128 | [Longest Consecutive Sequence](https://leetcode.com/problems/longest-consecutive-sequence/) | 🟡 Medium | [`lt128.cpp`](a/lt128.cpp) |
| 133 | [Clone Graph](https://leetcode.com/problems/clone-graph/) | 🟡 Medium | [`lt133.cpp`](a/lt133.cpp) |
| 146 | [LRU Cache](https://leetcode.com/problems/lru-cache/) | 🟡 Medium | [`lt146.cpp`](a/lt146.cpp) |
| 198 | [House Robber](https://leetcode.com/problems/house-robber/) | 🟡 Medium | [`lt198.cpp`](a/lt198.cpp) |
| 200 | [Number of Islands](https://leetcode.com/problems/number-of-islands/) | 🟡 Medium | [`lt200.cpp`](a/lt200.cpp) |
| 210 | [Course Schedule II](https://leetcode.com/problems/course-schedule-ii/) | 🟡 Medium | [`lt210.cpp`](a/lt210.cpp) |
| 236 | [Lowest Common Ancestor of a Binary Tree](https://leetcode.com/problems/lowest-common-ancestor-of-a-binary-tree/) | 🟡 Medium | [`lt236.cpp`](a/lt236.cpp) |
| 238 | [Product of Array Except Self](https://leetcode.com/problems/product-of-array-except-self/) | 🟡 Medium | [`lt238.cpp`](a/lt238.cpp) |
| 268 | [Missing Number](https://leetcode.com/problems/missing-number/) | 🟢 Easy | [`lt268.cpp`](a/lt268.cpp) |
| 312 | [Burst Balloons](https://leetcode.com/problems/burst-balloons/) | 🔴 Hard | [`lt312.cpp`](a/lt312.cpp) |
| 347 | [Top K Frequent Elements](https://leetcode.com/problems/top-k-frequent-elements/) | 🟡 Medium | [`lt347.cpp`](a/lt347.cpp) |
| 380 | [Insert Delete GetRandom O(1)](https://leetcode.com/problems/insert-delete-getrandom-o1/) | 🟡 Medium | [`lt380.cpp`](a/lt380.cpp) |
| 402 | [Remove K Digits](https://leetcode.com/problems/remove-k-digits/) | 🟡 Medium | [`lt402.cpp`](a/lt402.cpp) |
| 410 | [Split Array Largest Sum](https://leetcode.com/problems/split-array-largest-sum/) | 🔴 Hard | [`lt410.cpp`](a/lt410.cpp) |
| 493 | [Reverse Pairs](https://leetcode.com/problems/reverse-pairs/) | 🔴 Hard | [`lt493.cpp`](a/lt493.cpp) |
| 496 | [Next Greater Element I](https://leetcode.com/problems/next-greater-element-i/) | 🟢 Easy | [`lt496.cpp`](a/lt496.cpp) |
| 503 | [Next Greater Element II](https://leetcode.com/problems/next-greater-element-ii/) | 🟡 Medium | [`lt503.cpp`](a/lt503.cpp) |
| 692 | [Top K Frequent Words](https://leetcode.com/problems/top-k-frequent-words/) | 🟡 Medium | [`lt692.cpp`](a/lt692.cpp) |
| 696 | [Count Binary Substrings](https://leetcode.com/problems/count-binary-substrings/) | 🟢 Easy | [`lt696.cpp`](a/lt696.cpp) |
| 733 | [Flood Fill](https://leetcode.com/problems/flood-fill/) | 🟢 Easy | [`lt733.cpp`](a/lt733.cpp) |
| 735 | [Asteroid Collision](https://leetcode.com/problems/asteroid-collision/) | 🟡 Medium | [`lt735.cpp`](a/lt735.cpp) |
| 752 | [Open the Lock](https://leetcode.com/problems/open-the-lock/) | 🟡 Medium | [`lt752.cpp`](a/lt752.cpp) |
| 767 | [Reorganize String](https://leetcode.com/problems/reorganize-string/) | 🟡 Medium | [`lt767.cpp`](a/lt767.cpp) |
| 790 | [Domino and Tromino Tiling](https://leetcode.com/problems/domino-and-tromino-tiling/) | 🟡 Medium | [`lt790.cpp`](a/lt790.cpp) |
| 841 | [Keys and Rooms](https://leetcode.com/problems/keys-and-rooms/) | 🟡 Medium | [`lt841.cpp`](a/lt841.cpp) |
| 863 | [All Nodes Distance K in Binary Tree](https://leetcode.com/problems/all-nodes-distance-k-in-binary-tree/) | 🟡 Medium | [`lt863.cpp`](a/lt863.cpp) |
| 918 | [Maximum Sum Circular Subarray](https://leetcode.com/problems/maximum-sum-circular-subarray/) | 🟡 Medium | [`lt918.cpp`](a/lt918.cpp) |
| 924 | [Minimize Malware Spread](https://leetcode.com/problems/minimize-malware-spread/) | 🔴 Hard | [`lt924.cpp`](a/lt924.cpp) |
| 968 | [Binary Tree Cameras](https://leetcode.com/problems/binary-tree-cameras/) | 🔴 Hard | [`lt968.cpp`](a/lt968.cpp) |
| 994 | [Rotting Oranges](https://leetcode.com/problems/rotting-oranges/) | 🟡 Medium | [`lt994.cpp`](a/lt994.cpp) |
| 1004 | [Max Consecutive Ones III](https://leetcode.com/problems/max-consecutive-ones-iii/) | 🟡 Medium | [`lt1004.cpp`](a/lt1004.cpp) |
| 1011 | [Capacity To Ship Packages Within D Days](https://leetcode.com/problems/capacity-to-ship-packages-within-d-days/) | 🟡 Medium | [`lt1011.cpp`](a/lt1011.cpp) |
| 1235 | [Maximum Profit in Job Scheduling](https://leetcode.com/problems/maximum-profit-in-job-scheduling/) | 🔴 Hard | [`lt1235.cpp`](a/lt1235.cpp) |
| 1415 | [The k-th Lexicographical String of All Happy Strings of Length n](https://leetcode.com/problems/the-k-th-lexicographical-string-of-all-happy-strings-of-length-n/) | 🟡 Medium | [`lt1415.cpp`](a/lt1415.cpp) |
| 1423 | [Maximum Points You Can Obtain from Cards](https://leetcode.com/problems/maximum-points-you-can-obtain-from-cards/) | 🟡 Medium | [`lt1423.cpp`](a/lt1423.cpp) |
| 1723 | [Find Minimum Time to Finish All Jobs](https://leetcode.com/problems/find-minimum-time-to-finish-all-jobs/) | 🔴 Hard | [`lt1723.cpp`](a/lt1723.cpp) |
| 2101 | [Detonate the Maximum Bombs](https://leetcode.com/problems/detonate-the-maximum-bombs/) | 🟡 Medium | [`lt2101.cpp`](a/lt2101.cpp) |
| 2385 | [Amount of Time for Binary Tree to Be Infected](https://leetcode.com/problems/amount-of-time-for-binary-tree-to-be-infected/) | 🟡 Medium | [`lt2385.cpp`](a/lt2385.cpp) |

Other solutions in this folder (GeeksforGeeks / classic problems, named by topic):

- [`Aggressive Cows.cpp`](a/Aggressive%20Cows.cpp)
- [`Meeting Rooms II.cpp`](a/Meeting%20Rooms%20II.cpp)
- [`Sum Tree.cpp`](a/Sum%20Tree.cpp)
- [`allocate_minimum_page.cpp`](a/allocate_minimum_page.cpp)
- [`childrenSumProperty.cpp`](a/childrenSumProperty.cpp)
- [`min_num_platform_req.cpp`](a/min_num_platform_req.cpp)

### Blind 75 — `a/blind 75`

| # | Problem | Difficulty | Solution |
|---:|---|---|---|
| 100 | [Same Tree](https://leetcode.com/problems/same-tree/) | 🟢 Easy | [`;t100.cpp`](a/blind%2075/%3Bt100.cpp) |
| 104 | [Maximum Depth of Binary Tree](https://leetcode.com/problems/maximum-depth-of-binary-tree/) | 🟢 Easy | [`lt104.cpp`](a/blind%2075/lt104.cpp) |
| 572 | [Subtree of Another Tree](https://leetcode.com/problems/subtree-of-another-tree/) | 🟢 Easy | [`l;t572.cpp`](a/blind%2075/l%3Bt572.cpp) |

### Backtracking — `backtracking`

| # | Problem | Difficulty | Solution |
|---:|---|---|---|
| 17 | [Letter Combinations of a Phone Number](https://leetcode.com/problems/letter-combinations-of-a-phone-number/) | 🟡 Medium | [`lt17.cpp`](backtracking/lt17.cpp) |
| 39 | [Combination Sum](https://leetcode.com/problems/combination-sum/) | 🟡 Medium | [`lt39.cpp`](backtracking/lt39.cpp) |
| 40 | [Combination Sum II](https://leetcode.com/problems/combination-sum-ii/) | 🟡 Medium | [`lt40.cpp`](backtracking/lt40.cpp) |
| 46 | [Permutations](https://leetcode.com/problems/permutations/) | 🟡 Medium | [`lt46.cpp`](backtracking/lt46.cpp) |
| 77 | [Combinations](https://leetcode.com/problems/combinations/) | 🟡 Medium | [`lt77.cpp`](backtracking/lt77.cpp) |
| 79 | [Word Search](https://leetcode.com/problems/word-search/) | 🟡 Medium | [`lt79.cpp`](backtracking/lt79.cpp) |
| 131 | [Palindrome Partitioning](https://leetcode.com/problems/palindrome-partitioning/) | 🟡 Medium | [`lt131.cpp`](backtracking/lt131.cpp) |
| 216 | [Combination Sum III](https://leetcode.com/problems/combination-sum-iii/) | 🟡 Medium | [`lt216.cpp`](backtracking/lt216.cpp) |
| 377 | [Combination Sum IV](https://leetcode.com/problems/combination-sum-iv/) | 🟡 Medium | [`lt377.cpp`](backtracking/lt377.cpp) |
| 491 | [Non-decreasing Subsequences](https://leetcode.com/problems/non-decreasing-subsequences/) | 🟡 Medium | [`lt491.cpp`](backtracking/lt491.cpp) |
| 980 | [Unique Paths III](https://leetcode.com/problems/unique-paths-iii/) | 🔴 Hard | [`lt980.cpp`](backtracking/lt980.cpp) |
| 1601 | [Maximum Number of Achievable Transfer Requests](https://leetcode.com/problems/maximum-number-of-achievable-transfer-requests/) | 🔴 Hard | [`lt1601.cpp`](backtracking/lt1601.cpp) |
| 2305 | [Fair Distribution of Cookies](https://leetcode.com/problems/fair-distribution-of-cookies/) | 🟡 Medium | [`lt2305.cpp`](backtracking/lt2305.cpp) |
| 3149 | [Find the Minimum Cost Array Permutation](https://leetcode.com/problems/find-the-minimum-cost-array-permutation/) | 🔴 Hard | [`lt3149.cpp`](backtracking/lt3149.cpp) |

### Company-tagged: Microsoft — `microsoft`

| # | Problem | Difficulty | Solution |
|---:|---|---|---|
| 99 | [Recover Binary Search Tree](https://leetcode.com/problems/recover-binary-search-tree/) | 🟡 Medium | [`lt99.cpp`](microsoft/lt99.cpp) |

Other solutions in this folder (GeeksforGeeks / classic problems, named by topic):

- [`Generate Valid IP Addresses from String.cpp`](microsoft/Generate%20Valid%20IP%20Addresses%20from%20String.cpp)

### Miscellaneous (repo root) — `/`

| # | Problem | Difficulty | Solution |
|---:|---|---|---|
| 5 | [Longest Palindromic Substring](https://leetcode.com/problems/longest-palindromic-substring/) | 🟡 Medium | [`lt5.cpp`](lt5.cpp) |
| 15 | [3Sum](https://leetcode.com/problems/3sum/) | 🟡 Medium | [`lt15.cpp`](lt15.cpp) |
| 18 | [4Sum](https://leetcode.com/problems/4sum/) | 🟡 Medium | [`lt18.cpp`](lt18.cpp) |
| 32 | [Longest Valid Parentheses](https://leetcode.com/problems/longest-valid-parentheses/) | 🔴 Hard | [`lt32.cpp`](lt32.cpp) |
| 116 | [Populating Next Right Pointers in Each Node](https://leetcode.com/problems/populating-next-right-pointers-in-each-node/) | 🟡 Medium | [`lt116.cpp`](lt116.cpp) |
| 213 | [House Robber II](https://leetcode.com/problems/house-robber-ii/) | 🟡 Medium | [`lt213.cpp`](lt213.cpp) |
| 399 | [Evaluate Division](https://leetcode.com/problems/evaluate-division/) | 🟡 Medium | [`lt399.cpp`](lt399.cpp) |
| 455 | [Assign Cookies](https://leetcode.com/problems/assign-cookies/) | 🟢 Easy | [`lt455.cpp`](lt455.cpp) |
| 540 | [Single Element in a Sorted Array](https://leetcode.com/problems/single-element-in-a-sorted-array/) | 🟡 Medium | [`lt540.cpp`](lt540.cpp) |
| 553 | [Optimal Division](https://leetcode.com/problems/optimal-division/) | 🟡 Medium | [`lt553.cpp`](lt553.cpp) |
| 662 | [Maximum Width of Binary Tree](https://leetcode.com/problems/maximum-width-of-binary-tree/) | 🟡 Medium | [`lt662.cpp`](lt662.cpp) |
| 698 | [Partition to K Equal Sum Subsets](https://leetcode.com/problems/partition-to-k-equal-sum-subsets/) | 🟡 Medium | [`lt698.cpp`](lt698.cpp) |
| 753 | [Cracking the Safe](https://leetcode.com/problems/cracking-the-safe/) | 🔴 Hard | [`lt753.cpp`](lt753.cpp) |
| 785 | [Is Graph Bipartite?](https://leetcode.com/problems/is-graph-bipartite/) | 🟡 Medium | [`lt785.cpp`](lt785.cpp) |
| 847 | [Shortest Path Visiting All Nodes](https://leetcode.com/problems/shortest-path-visiting-all-nodes/) | 🔴 Hard | [`lt847.cpp`](lt847.cpp) |
| 886 | [Possible Bipartition](https://leetcode.com/problems/possible-bipartition/) | 🟡 Medium | [`lt886.cpp`](lt886.cpp) |
| 931 | [Minimum Falling Path Sum](https://leetcode.com/problems/minimum-falling-path-sum/) | 🟡 Medium | [`lt931.cpp`](lt931.cpp) |
| 990 | [Satisfiability of Equality Equations](https://leetcode.com/problems/satisfiability-of-equality-equations/) | 🟡 Medium | [`lt990.cpp`](lt990.cpp) |
| 1197 | [Minimum Knight Moves](https://leetcode.com/problems/minimum-knight-moves/) | 🟡 Medium | [`lt1197.cpp`](lt1197.cpp) |
| 1260 | [Shift 2D Grid](https://leetcode.com/problems/shift-2d-grid/) | 🟢 Easy | [`lt1260.cpp`](lt1260.cpp) |
| 1289 | [Minimum Falling Path Sum II](https://leetcode.com/problems/minimum-falling-path-sum-ii/) | 🔴 Hard | [`lt1289.cpp`](lt1289.cpp) |
| 1293 | [Shortest Path in a Grid with Obstacles Elimination](https://leetcode.com/problems/shortest-path-in-a-grid-with-obstacles-elimination/) | 🔴 Hard | [`lt1293.cpp`](lt1293.cpp) |
| 1345 | [Jump Game IV](https://leetcode.com/problems/jump-game-iv/) | 🔴 Hard | [`lt1345.cpp`](lt1345.cpp) |
| 1765 | [Map of Highest Peak](https://leetcode.com/problems/map-of-highest-peak/) | 🟡 Medium | [`lt1765.cpp`](lt1765.cpp) |
| 1926 | [Nearest Exit from Entrance in Maze](https://leetcode.com/problems/nearest-exit-from-entrance-in-maze/) | 🟡 Medium | [`lt1926.cpp`](lt1926.cpp) |
| 1928 | [Minimum Cost to Reach Destination in Time](https://leetcode.com/problems/minimum-cost-to-reach-destination-in-time/) | 🔴 Hard | [`lt1928.cpp`](lt1928.cpp) |
| 2096 | [Step-By-Step Directions From a Binary Tree Node to Another](https://leetcode.com/problems/step-by-step-directions-from-a-binary-tree-node-to-another/) | 🟡 Medium | [`lt2096.cpp`](lt2096.cpp) |
| 2258 | [Escape the Spreading Fire](https://leetcode.com/problems/escape-the-spreading-fire/) | 🔴 Hard | [`lt2258.cpp`](lt2258.cpp) |
| 2799 | [Count Complete Subarrays in an Array](https://leetcode.com/problems/count-complete-subarrays-in-an-array/) | 🟡 Medium | [`lt2799.cpp`](lt2799.cpp) |

Other solutions in this folder (GeeksforGeeks / classic problems, named by topic):

- [`1_knapsack.cpp`](1_knapsack.cpp)
- [`AbsoluteListSorting.cpp`](AbsoluteListSorting.cpp)
- [`Largest BST in a Binary Tree.cpp`](Largest%20BST%20in%20a%20Binary%20Tree.cpp)
- [`alien_dict.cpp`](alien_dict.cpp)
- [`book_store.cpp`](book_store.cpp)
- [`count_inversion.cpp`](count_inversion.cpp)
- [`krushakls.cpp`](krushakls.cpp)
- [`lfu.cpp`](lfu.cpp)
- [`multiplication.cpp`](multiplication.cpp)
- [`next_greater_element.cpp`](next_greater_element.cpp)
- [`parking_lot.cpp`](parking_lot.cpp)
- [`pizza-price.cpp`](pizza-price.cpp)
- [`postfix_eval.cpp`](postfix_eval.cpp)
- [`rough.cpp`](rough.cpp)
- [`single_valued_subtree.cpp`](single_valued_subtree.cpp)
- [`unionByRank.cpp`](unionByRank.cpp)
- [`unionBySize.cpp`](unionBySize.cpp)

### Low-level design — `LLD/`

- [`1.cpp`](LLD/1.cpp): a copy-paste clipboard system built on a doubly linked list and hash map (LRU-style ordering)

## ▶️ Running a solution

Each file is a self-contained LeetCode-style `class Solution`. To run one locally, add a `main()` with test input and compile:

```bash
g++ -std=c++17 -O2 -o sol neetcode/lt981.cpp && ./sol
```

Or paste the `Solution` class straight into the LeetCode editor.

## 🎯 Goals

- Solve the daily problem consistently and grow the `potd/` log
- Finish the NeetCode 150 roadmap
- Add time and space complexity notes to every solution

## 👤 Author

**Alok Kumar Singh**, AI Engineer
[GitHub](https://github.com/aloksingh017) · [LinkedIn](https://www.linkedin.com/in/aloksingh017/)

⭐ If you find these solutions useful, consider starring the repo!
