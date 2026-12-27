# GeeksforGeeks DSA Solutions

<p align="center">
  <strong>A structured collection of Data Structures and Algorithms solutions in C++.</strong>
  <br />
  Practicing problem-solving, strengthening fundamentals, and preparing for technical interviews.
</p>

<p align="center">
  <a href="https://www.geeksforgeeks.org/">
    <img src="https://img.shields.io/badge/Platform-GeeksforGeeks-2F8D46?style=for-the-badge&logo=geeksforgeeks&logoColor=white" alt="GeeksforGeeks" />
  </a>
  <img src="https://img.shields.io/badge/Language-C%2B%2B-00599C?style=for-the-badge&logo=cplusplus&logoColor=white" alt="C++" />
  <!-- SOLUTION_COUNT_BADGE_START -->
  <img src="https://img.shields.io/badge/Solutions-43-6C5CE7?style=for-the-badge" alt="43 solutions" />
  <!-- SOLUTION_COUNT_BADGE_END -->
  <img src="https://img.shields.io/badge/Organization-By%20Difficulty-34495E?style=for-the-badge" alt="Organized by difficulty" />
</p>

---

## About the Repository

This repository contains my solutions to **GeeksforGeeks practice problems**, implemented in **C++** and organized by problem difficulty.

The goal is to maintain a readable and well-structured record of my DSA practice. Each problem has its own folder, making it easier to locate a solution, revisit an approach, and revise important concepts during interview preparation.

The collection is updated as I solve more problems.

## Repository Overview

The counts below are generated automatically from the solution folders. Whenever new problem solutions are pushed to a difficulty folder, GitHub Actions recalculates the numbers and updates this section and the solution badge.

<!-- SOLUTION_STATS_START -->
| Difficulty | Problems | Browse |
|:--|--:|:--|
| Basic | 5 | [View Basic solutions](https://github.com/anuragverma4895/GfG/tree/main/Difficulty%3A%20Basic) |
| Easy | 17 | [View Easy solutions](https://github.com/anuragverma4895/GfG/tree/main/Difficulty%3A%20Easy) |
| Medium | 17 | [View Medium solutions](https://github.com/anuragverma4895/GfG/tree/main/Difficulty%3A%20Medium) |
| Hard | 4 | [View Hard solutions](https://github.com/anuragverma4895/GfG/tree/main/Difficulty%3A%20Hard) |
| **Total** | **43** | **Across all difficulty levels** |
<!-- SOLUTION_STATS_END -->

**Counting rule:** A problem is counted once when its difficulty folder contains at least one `.cpp` file. Multiple C++ files inside the same problem folder do not inflate the count.

## Topics Covered

The problems in this repository provide practice across a range of DSA concepts, including:

- **Arrays:** traversal, rotation, rearrangement, subarrays, and searching.
- **Strings:** anagrams, common prefixes, and string manipulation.
- **Bit Manipulation:** set bits, XOR, bit positions, and power-of-two checks.
- **Linked Lists:** middle node, list operations, and linked-list transformations.
- **Trees and BSTs:** traversals, views, tree properties, and BST operations.
- **Stacks and Sorting:** next greater element, histogram area, merge sort, and sorting techniques.
- **Recursion and Backtracking:** recursive problem-solving and power-set generation.
- **Dynamic Programming:** knapsack and other optimization-oriented problems.
- **Graphs:** graph-based ordering and related problem-solving techniques.

## Repository Structure

Problems are grouped by their GeeksforGeeks difficulty level. Each problem is stored in a separate folder containing its C++ solution and, where available, a problem-specific README with the statement, examples, constraints, or related information.

```text
GfG/
├── Difficulty: Basic/
│   ├── Bit Difference/
│   │   ├── README.md
│   │   └── bit-difference.cpp
│   ├── First Set Bit/
│   └── ...
│
├── Difficulty: Easy/
│   ├── Anagram/
│   │   ├── README.md
│   │   └── anagram.cpp
│   ├── Middle of a Linked List/
│   └── ...
│
├── Difficulty: Medium/
│   ├── Merge Sort/
│   │   ├── README.md
│   │   └── merge-sort.cpp
│   ├── Kadane's Algorithm/
│   └── ...
│
├── Difficulty: Hard/
│   ├── Alien Dictionary/
│   │   ├── README.md
│   │   └── alien-dictionary.cpp
│   └── ...
│
└── README.md
```

## How to Use This Repository

1. Select a difficulty folder based on the problem you want to practice.
2. Open the individual problem folder.
3. Read its `README.md` when available to review the statement and examples.
4. Explore the corresponding `.cpp` file to study the implementation.
5. Try solving the problem independently before referring to the solution.

You can also use the directory structure to revise a particular difficulty level or revisit a topic before coding assessments and technical interviews.

## Solution Format

- Solutions are written in **C++**.
- Source files use descriptive, lowercase, hyphen-separated names.
- Problems are kept in individual folders to make navigation straightforward.
- Some solutions follow the function or `Solution` class format expected by the GeeksforGeeks judge.

> **Note:** Several submissions use the GeeksforGeeks judge format rather than a standalone C++ program. To compile them locally, you may need the appropriate headers and a driver code.

## Automatic Progress Tracking

The workflow in [`.github/workflows/update-solution-counts.yml`](https://github.com/anuragverma4895/GfG/blob/main/.github/workflows/update-solution-counts.yml) runs whenever changes are pushed under a difficulty folder. It counts problem folders containing C++ solution files and commits updated statistics to this README. It can also be run manually from the **Actions** tab.

## Suggestions

Suggestions, alternative approaches, and corrections are welcome. Comparing different solutions is a useful way to understand trade-offs in time complexity, space complexity, and implementation.

---

<p align="center">
  <strong>Maintained by <a href="https://github.com/anuragverma4895">Anurag Verma</a></strong>
  <br />
  <sub>Consistent practice. Clear logic. Continuous improvement.</sub>
</p>
