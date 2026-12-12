
# AI 8-Puzzle Search Algorithms

### Artificial Intelligence | C++ | Heuristic Search | Algorithm Optimisation

![C++](https://img.shields.io/badge/C++-Programming-blue)
![AI](https://img.shields.io/badge/AI-State_Space_Search-purple)
![Algorithms](https://img.shields.io/badge/Algorithms-UCS_and_A_Star-green)
![Analysis](https://img.shields.io/badge/Performance-Analysis-orange)

## Project Overview

An artificial intelligence project focused on solving the 8-puzzle problem using state-space search algorithms and heuristic evaluation.

The project compares Uniform Cost Search and two A* search configurations to evaluate computational efficiency, solution path length, execution time and memory-related performance.

| Category | Details |
|---|---|
| Project Type | Individual Academic AI Project |
| University | Massey University |
| Course | Artificial Intelligence |
| Year | 2026 |
| Language | C++ |
| Problem | 8-Puzzle |
| Search Configurations | 3 |
| Recorded Experiments | 15 |
| Data Analysis | Microsoft Excel |

## Key Features

- State-space search and puzzle solving.
- Uniform Cost Search with a strict expanded list.
- A* Search with a strict expanded list.
- Misplaced Tiles heuristic.
- Manhattan Distance heuristic.
- Heap-based priority management.
- Hash-based expanded-state tracking.
- Duplicate-state detection.
- Local loop avoidance.
- Solution path generation.
- Search performance measurement.
- Comparative experimental analysis.

## The 8-Puzzle Problem

The 8-puzzle consists of eight numbered tiles and one empty space arranged on a 3 × 3 board.

The objective is to transform an initial configuration into a specified goal configuration through legal tile movements.

### Example Initial State

```text
6 3 8
5 4 1
7 2 _
```

### Goal State

```text
1 2 3
4 5 6
7 8 _
```

The empty space can move up, down, left or right when permitted by the board boundaries.

## Search Architecture

```mermaid
flowchart TD
    A[Initial Puzzle State] --> B[Select Search Algorithm]
    B --> C[Uniform Cost Search]
    B --> D[A* Misplaced Tiles]
    B --> E[A* Manhattan Distance]
    C --> F[Heap-Based Frontier]
    D --> F
    E --> F
    F --> G[Select Best State]
    G --> H{Goal Reached?}
    H -->|Yes| I[Return Solution Path]
    H -->|No| J[Expanded-State Tracking]
    J --> K[Generate Legal Successors]
    K --> F
    I --> L[Performance Analysis]
```

## Search Algorithms

### Uniform Cost Search

Prioritises states according to their accumulated path cost.

```text
Priority = g(n)
```

### A* Search

Combines accumulated path cost with an estimated remaining cost.

```text
f(n) = g(n) + h(n)
```

- g(n): Cost from the initial state.
- h(n): Estimated cost to the goal.
- f(n): Estimated total solution cost.

### Misplaced Tiles Heuristic

Counts numbered tiles that are not in their goal positions.

### Manhattan Distance Heuristic

Calculates the sum of horizontal and vertical distances between numbered tiles and their goal positions.

## Data Structures and Search Techniques

| Technique | Purpose |
|---|---|
| C++ vector | Stores frontier nodes |
| Binary heap | Prioritises search states |
| unordered_set | Tracks expanded states |
| Custom comparators | Orders nodes by search cost |
| Expanded list | Prevents repeated state expansion |
| Duplicate detection | Reduces redundant search operations |

## Experimental Results

Five puzzle configurations were evaluated using all three search configurations.

### State Expansions

| Solution Length | Uniform Cost | A* Misplaced Tiles | A* Manhattan |
|---:|---:|---:|---:|
| 6 | 87 | 8 | 7 |
| 15 | 7,541 | 228 | 27 |
| 19 | 35,696 | 1,220 | 20 |
| 22 | 97,044 | 6,493 | 600 |
| 28 | 177,000 | 52,779 | 3,914 |

### Performance Comparison: 28-Move Puzzle

| Metric | Uniform Cost | A* Misplaced Tiles | A* Manhattan |
|---|---:|---:|---:|
| Solution Length | 28 | 28 | 28 |
| State Expansions | 177,000 | 52,779 | 3,914 |
| Maximum Queue Length | 31,210 | 21,432 | 2,061 |
| Execution Time (seconds) | 58.441 | 10.794 | 0.067 |
| Attempted Re-expansions | 45,471 | 5,222 | 248 |

## Key Performance Findings

For the recorded 28-move puzzle, A* Manhattan Distance achieved:

- Approximately 97.8% fewer state expansions than Uniform Cost Search.
- Approximately 92.6% fewer state expansions than A* Misplaced Tiles.
- Approximately 93.4% lower maximum queue length than Uniform Cost Search.
- Approximately 872 times faster recorded execution than Uniform Cost Search.
- The same solution length as both alternative search configurations.

Manhattan Distance produced the lowest recorded state expansion count across all five tested puzzle configurations.

These findings demonstrate the importance of heuristic selection in improving search efficiency.

Execution times are environment-dependent and represent recorded experimental results rather than universal performance guarantees.

## Performance Metrics

The experimental analysis recorded:

- Solution path length.
- Number of state expansions.
- Maximum queue length.
- Execution time.
- Deletions from the middle of the heap.
- Local loops avoided.
- Attempted node re-expansions.
- Generated solution paths.

## Project Work

- Uniform Cost Search implementation.
- A* search implementation.
- Heap-based frontier management.
- Strict expanded-list handling.
- Duplicate-state management.
- Heuristic-based search evaluation.
- Experimental testing across multiple puzzle difficulties.
- Performance measurement and comparison.
- Analysis of algorithm efficiency.
- Technical documentation.

## Technical Competencies Demonstrated

- C++ programming
- Artificial intelligence
- Algorithm design
- State-space search
- Heuristic search
- Data structures
- Binary heaps
- Hash-based collections
- Search optimisation
- Computational problem-solving
- Performance benchmarking
- Experimental testing
- Data analysis
- Technical documentation


## Project Visualisations

### State Expansion Comparison

<img src="state-expansions.png" width="800">

Comparison of search efficiency across five puzzle difficulties.

### Execution Time Comparison

<img src="execution-time.png" width="800">

Comparison of recorded execution times for Uniform Cost Search, A* Misplaced Tiles and A* Manhattan Distance.

### Maximum Queue Length Comparison

<img src="maximum-queue-length.png" width="800">

Comparison of frontier storage requirements across all three search configurations.

## Future Enhancements

- Additional heuristic functions.
- Automated performance benchmarking.
- Larger puzzle configurations.
- Memory usage profiling.
- Interactive solution visualisation.
- Comparison with additional search algorithms.

## Acknowledgements

This academic project uses a university-provided 8-puzzle starter framework developed by Dr Napoleon Reyes at Massey University.

The supplied framework is not claimed as original work.

## Repository Purpose

This repository presents the project's search algorithms, technical design, experimental results and performance analysis as part of my software engineering portfolio.

University-provided source code is excluded from public distribution unless publication permission is confirmed.

## Author

**Roqaiya Alimi**

Computer Science Graduate | Software Engineering Student

[GitHub](https://github.com/roqaiyaalimi) | [LinkedIn](https://www.linkedin.com/in/roqaiya-alimi-b9556a252)

*Engineering reliable solutions. Driving innovation. Pursuing excellence.*
