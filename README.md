# 2-Cup Water Jug Problem Solver (BFS)

An elegant Python implementation that solves the classic **Water Jug Puzzle** using the **Breadth-First Search (BFS)** algorithm. Given two cups with different maximum capacities, the script finds the shortest, most optimal sequence of steps to reach a target volume configuration.

---

## The Problem & Rules

You are given two cups, **Cup A** and **Cup B**, with maximum capacities $A$ and $B$ liters respectively. Initially, both cups are empty `(0, 0)`. The goal is to reach a specific target state `(goal_A, goal_B)`.

At any given point, the algorithm can perform one of **6 legal state transitions**:
1. **Fill Cup A:** Fill Cup A completely to its maximum capacity.
2. **Fill Cup B:** Fill Cup B completely to its maximum capacity.
3. **Empty Cup A:** Empty Cup A completely onto the ground.
4. **Empty Cup B:** Empty Cup B completely onto the ground.
5. **Pour A $\rightarrow$ B:** Pour water from Cup A into Cup B until Cup B is full or Cup A is empty.
6. **Pour B $\rightarrow$ A:** Pour water from Cup B into Cup A until Cup A is full or Cup B is empty.

---

## How the Algorithm Works

Because we want to find the **shortest path** (the fewest steps possible) to the goal state, the script utilizes a **Breadth-First Search (BFS)** graph traversal. 

* It uses a queue (`collections.deque`) to explore states layer-by-layer.
* It maintains a `visited` set to ensure it never processes the same cup configuration twice, preventing infinite loops.
* A `parent` dictionary maps each state to its predecessor, allowing the program to backtrack and print the exact step-by-step resolution path once the goal is discovered.

---

## Installation & Requirements

### Prerequisites
* **Python 3.x** installed.

This project uses standard, built-in Python libraries (`collections.deque`), meaning **no external dependencies or pip installations are required**.

