# Module Outline: Algorithms, Data Structures & Connectionist AI

## Prerequisite knowledge

- Algebra I.
- No programming experience required.
- Ability to read and understand simple concepts and think of problems, solutions and applications in real life.

## Intended learning outcomes

A beginner at the end of this journey should be able to:

1. Describe an algorithm by definition, pseudocode or code and explain how it differs from a program.
2. Compare algorithms using Big-O and decide which is faster for a large input.
3. Choose a suitable design strategy for a simple problem and justify the choice.
4. Trace linear search, binary search and at least two sorting algorithms on any given list/set.
5. Choose a suitable data structure for any problem and explain the choice.
6. Explain how connectionist AI differs from rule-based AI, and how supervised learning differs from unsupervised learning.
7. Explain the concept of a perceptron and how it makes decisions.
8. Explain why one perceptron cannot learn XOR.
9. Describe how a network learns using loss and gradient descent, at the level of intuition.
10. Recognise overfitting and explain why data is split into training, validation and test sets.

## Contents

**Part 1: Algorithms**

- [1.1 What Is an Algorithm?](part1-algorithms/1.1-what-is-an-algorithm.md)
- [1.2 Measuring Efficiency: Big-O](part1-algorithms/1.2-big-o.md)
- [1.3 Searching: Linear and Binary Search](part1-algorithms/1.3-searching.md)
- [1.4 Sorting](part1-algorithms/1.4-sorting.md)
- [1.5 Recursion](part1-algorithms/1.5-recursion.md)
- [1.6 Algorithm Design Strategies](part1-algorithms/1.6-design-strategies.md)

**Part 2: Data Structures**

- [2.1 Arrays and Linked Lists](part2-data-structures/2.1-arrays-linked-lists.md)
- [2.2 Stacks and Queues](part2-data-structures/2.2-stacks-queues.md)
- [2.3 Hash Tables](part2-data-structures/2.3-hash-tables.md)
- [2.4 Trees, Binary Search Trees and Heaps](part2-data-structures/2.4-trees.md)
- [2.5 Graphs, BFS and DFS](part2-data-structures/2.5-graphs.md)

**Part 3: Connectionist AI**

- [3.1 From Rules to Learning](part3-connectionist-ai/3.1-rules-to-learning.md)
- [3.2 The Perceptron](part3-connectionist-ai/3.2-perceptron.md)
- [3.3 Multi-layer Networks](part3-connectionist-ai/3.3-multilayer-networks.md)
- [3.4 How Networks Learn](part3-connectionist-ai/3.4-learning.md)
- [3.5 Training in Practice: Data and Overfitting](part3-connectionist-ai/3.5-training-practice.md)
- [3.6 Deep Learning Today: CNNs, RNNs, Transformers](part3-connectionist-ai/3.6-deep-learning-today.md)
- [3.7 Confidently Wrong: Adversarial Examples](part3-connectionist-ai/3.7-confidently-wrong.md)

## Topics and subtopics

Each topic below has learning outcomes, explanations of its terms, at least one worked example, learner questions, checked answers and references.

### Part 1: Algorithms

| # | Topic | Subtopics | Planned example/activity |
| --- | --- | --- | --- |
| 1.1 | What Is an Algorithm? | Definition, properties; algorithm vs program; pseudocode; flowcharts; sequence, selection, repetition | Largest number in a list; flowchart |
| 1.2 | Measuring Efficiency: Big-O | Step counting; O(1), O(log n), O(n), O(n log n), O(n²); worst case; constants | Step counts at n = 10, 1k, 1M; rank snippets |
| 1.3 | Searching: Linear and Binary Search | Linear; binary; sorted-list requirement; O(n) vs O(log n) | Trace 23 in a 10-item list; guess 1-100 in 7 tries; odd length, missing value |
| 1.4 | Sorting | Selection, insertion; merge; divide and conquer; O(n²) vs O(n log n) | Merge sort [38, 27, 43, 3, 9, 82, 10]; card sort |
| 1.5 | Recursion | Base case; recursive case; call stack; factorial, sum | factorial(4) call stack |
| 1.6 | Algorithm Design Strategies | Brute force; greedy; divide and conquer; dynamic programming; memoisation | Van loading: greedy fails, then the DP table; heaviest parcel by divide and conquer |

### Part 2: Data Structures

| # | Topic | Subtopics | Planned example/activity |
| --- | --- | --- | --- |
| 2.1 | Arrays and Linked Lists | Contiguous storage; indexing; nodes, pointers; access, insert, delete costs; matrices | Insert into array vs linked list; weight matrix |
| 2.2 | Stacks and Queues | LIFO, FIFO; push, pop, enqueue, dequeue; applications | Bracket check; undo, printer queue |
| 2.3 | Hash Tables | Hash functions; buckets; collisions, chaining; O(1) average | Five names mod 7; collisions |
| 2.4 | Trees, Binary Search Trees and Heaps | Tree terms; BST insert/search; balanced vs degenerate; heaps, priority queues | BST from [50, 30, 70, 20, 40, 60, 80]; min-heap triage |
| 2.5 | Graphs, BFS and DFS | Nodes, edges, adjacency lists; BFS; DFS; weighted graphs, Dijkstra | Metro fewest stops; 9 km vs 7 km |

### Part 3: Connectionist AI

| # | Topic | Subtopics | Planned example/activity |
| --- | --- | --- | --- |
| 3.1 | From Rules to Learning | Symbolic vs connectionist; biological vs artificial neuron; supervised vs unsupervised; timeline | Spam rules vs learned; classify tasks |
| 3.2 | The Perceptron | Weighted sum; bias; threshold; learning from mistakes; XOR limit | Car door light; a spam-filter correction; XOR impossible |
| 3.3 | Multi-layer Networks | Door-light XOR; why one threshold fails; hidden and output layers; forward pass | Car door light: three neurons, then remove two |
| 3.4 | How Networks Learn | Loss; downhill step; learning rate; backprop as blame | Minimise w² from 4 with learning rate 0.1 |
| 3.5 | Training in Practice: Data and Overfitting | Train/validation/test split; overfitting, underfitting; generalisation; remedies | TensorFlow Playground; label 3 loss curves |
| 3.6 | Deep Learning Today: CNNs, RNNs, Transformers | CNNs; RNNs; transformers; applications; limitations | Match 5 applications to architectures |
| 3.7 | Confidently Wrong: Adversarial Examples | Pixels to scores; chosen changes; confidence vs correctness; real-world cases; defences and limits | Panda image with a tiny change; make a classifier unsure |

The study guide, slides, video tutorials and mini lecture are tracked separately.
