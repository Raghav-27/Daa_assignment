***Assignment-03 & 04(DAA_AAKASH RAGHAV)***
***SHORT ANSWERS (SECTION-A)***


1. **Polynomial time reducibility**, denoted as A ≤_P B, means that problem A can be solved using a polynomial-time algorithm that makes calls to an oracle solving problem B. This transformation preserves efficiency—if B is solvable in polynomial time, then so is A. It establishes a hierarchy of problem difficulty within the polynomial domain.

For example, the Vertex Cover problem reduces to the Independent Set problem in polynomial time. Given a graph and integer k for Vertex Cover, construct the complement graph; a vertex cover of size k exists if and only if an independent set of size |V|−k exists in the complement. This reduction shows both problems have equivalent computational hardness in the NP class.

2. **NP Packet Graph**
The NP Packet Graph problem refers to the decision version of packet routing on graphs, where given a graph G=(V,E), a set of packets with sources and destinations in V, and integer capacities k on edges, the question is whether there exists a routing schedule that delivers all packets to their destinations without exceeding any edge capacity at any time step, verifiable in polynomial time via simulation of the proposed paths. This problem models network congestion in communication systems and is NP-complete, as solutions can be checked efficiently but finding optimal routings is computationally hard due to exponential path combinations.

**NP Scheduling Problem**
The NP Scheduling Problem encompasses decision variants like whether a set of n jobs, each with processing time p_i and deadlines d_i, can be scheduled on m identical machines to complete all by a global deadline D without preemption, where a "yes" instance includes a verifiable assignment of jobs to machines and time slots. It is a canonical NP-complete problem in operations research, arising in manufacturing and computing, with polynomial verification through execution simulation but exponential search space from permutation possibilities.

**Differentiation:**
**Domain and Modeling**:  
  **NP Packet Graph** deals with routing packets in a communication network represented as a graph, where edges have capacity constraints and packets must follow paths without violating bandwidth or delay limits.  
  **NP Scheduling Problem** focuses on assigning jobs or tasks to machines over time, with constraints like processing time, deadlines, or precedence relations.

**Objective and Constraints**:  
  **NP Packet Graph** aims to determine if all packets can be routed to their destinations simultaneously without exceeding edge capacities at any time step, emphasizing congestion control.  
  **NP Scheduling Problem** seeks to check whether all jobs can be completed by a given deadline using limited machines, focusing on makespan, tardiness, or resource utilization.

**Verification and Structure**:  
  **NP Packet Graph** verifies a solution by simulating packet movement along specified paths and checking capacity violations across time steps in a spatial network.  
  **NP Scheduling Problem** verifies by simulating job execution in sequence on assigned machines, ensuring no overlaps and adherence to temporal constraints like release times and deadlines.

3. **A non-deterministic algorithm** is that which allows multiple choices at each step and conceptually explores all correct paths simultaneously, accepting if any path leads to a solution. The running time is measured by the length of the shortest accepting path, not the total exploration. This model defines the complexity class NP.

For example, in the Subset Sum problem, a non-deterministic algorithm guesses a subset of numbers and verifies in linear time whether their sum equals the target. If such a subset exists, one path accepts; otherwise, all paths reject. This guessing and checking paradigm captures the essence of NP verification.

4. **A state space tree** is a tree where each node represents a partial solution or configuration of a problem, with the root as the initial state and leaves as complete (valid or invalid) solutions. It systematically organizes all possible decision sequences in combinatorial search problems.

Two common ways to search this tree are depth-first search (DFS) with backtracking, which explores as far as possible along one branch before retreating, and breadth-first search (BFS), which examines all nodes level by level. DFS is memory-efficient and used in 8-Queens or N-Queens, while BFS guarantees the shortest path to a solution but requires more memory.

5. The **Boolean Satisfiability (SAT)** problem determines whether a Boolean formula in conjunctive normal form (CNF) can be made true by assigning truth values to its variables. Each clause must be satisfied (at least one literal true) for the formula to be satisfiable.

For example, consider (x₁ ∨ ¬x₂ ∨ x₃) ∧ (¬x₁ ∨ x₂) ∧ (¬x₃). Assigning x₁ = false, x₂ = true, x₃ = false satisfies all clauses: first becomes true via x₂, second via x₂, and third via ¬x₃. Thus, this assignment proves the formula is satisfiable.

6. Cook’s Theorem states that **the Boolean Satisfiability Problem (SAT) is NP-complete. It was the first problem proven to be NP-complete, serving as the cornerstone for complexity theory.**

One major application is using SAT as a target for polynomial-time reductions to prove other problems are NP-complete. For instance, 3-SAT, Vertex Cover, and Hamiltonian Cycle are all reduced from SAT, establishing their membership in the NP-complete class.

7.  - **Solvability**:  
  **P** problems can be solved in polynomial time using deterministic algorithms.  
  **NP** problems cannot be guaranteed to be solved in polynomial time but can be verified in polynomial time.  
  **NP-complete** problems are in NP and are the hardest, as every NP problem reduces to them in polynomial time.  
  **NP-hard** problems are at least as hard as NP-complete but may not be in NP (no polynomial-time verification).

- **Membership in NP**:  
  **P** is a subset of NP (since solvable implies verifiable).  
  **NP** includes all problems with efficient certificate verification.  
  **NP-complete** problems are in NP and serve as reduction targets.  
  **NP-hard** problems may lie outside NP (e.g., optimization versions or undecidable problems).

- **Reduction Role**:  
  **P** does not require reductions to prove hardness.  
  **NP** problems can be reduced to NP-complete ones to show membership.  
  **NP-complete** problems are used as intermediate targets in Cook-Levin reductions.  
  **NP-hard** problems can have NP-complete problems reduced to them, but not vice versa.

- **Examples (Short Titles)**:  
  **P**: Matrix Chain Ordering, Bellman-Ford  
  **NP**: Subset Sum, Graph Isomorphism  
  **NP-complete**: 3-SAT, Vertex Cover  
  **NP-hard**: TSP Optimization, Halting Problem

8. **The Hamiltonian Cycle** problem asks whether an undirected graph has a cycle visiting each vertex exactly once and returning to the start. It is in NP because a given cycle can be checked in linear time for adjacency and vertex uniqueness.

It is also NP-complete, proven via reduction from 3-SAT or Vertex Cover. No polynomial-time algorithm exists unless P = NP. Backtracking explores paths in the state space tree but explodes exponentially due to high branching factor, making it impractical for large graphs despite correctness.

***SECTION B – Algorithm Applications & Coding***

9. **Core logic in one line:**
**Dijkstra’s algorithm** maintains a set of tentative distances from the source and repeatedly selects the unvisited vertex with the smallest tentative distance, updating its neighbors’ distances using non-negative edge weights until all reachable vertices are processed, guaranteeing the shortest path due to the greedy choice property.

# Dijkstra's Algorithm to find shortest path from a source vertex to all other vertices

```python
    function Dijkstra(Graph, source):
        # Step 1: Initialize distances and visited set
        for each vertex v in Graph:
            distance[v] = ∞
            previous[v] = None
        distance[source] = 0

        # Create a priority queue (min-heap)
        Q = set of all vertices in Graph

        while Q is not empty:
            # Step 2: Pick vertex u with smallest tentative distance
            u = vertex in Q with minimum distance[u]
            remove u from Q

            # Step 3: Update distances to all neighbors of u
            for each neighbor v of u:
                if v still in Q:
                    alt = distance[u] + weight(u, v)
                    if alt < distance[v]:
                        distance[v] = alt
                        previous[v] = u

        # Step 4: Return the shortest distance and path information
        return distance[], previous[]
```

10. **N-Queen Problem — Key Recursive Function (in Python)**

```python
# Function to solve N-Queen problem using Backtracking

def solveNQueens(board, row, N):
    """
    board : 2D list representing chessboard
    row   : current row to place a queen
    N     : total number of queens (size of board)
    """

    # Base case — if all queens are placed, print the solution
    if row == N:
        printBoard(board)
        return True

    # Try placing a queen in each column of the current row
    for col in range(N):

        # Check if the queen can be placed safely
        if isSafe(board, row, col, N):
            board[row][col] = 1          # Place the queen

            # Recursively place the rest of the queens
            if solveNQueens(board, row + 1, N):
                return True               # Found a valid solution

            board[row][col] = 0          # Backtrack if no solution found

    # If the queen cannot be placed in any column in this row
    return False
```
11. **0/1 Knapsack using Dynamic Programming (Pseudocode)**

```python
# 0/1 Knapsack using Dynamic Programming

def knapsackDP(weights, profits, capacity):
    n = len(weights)
    K = [[0 for w in range(capacity + 1)] for i in range(n + 1)]

    # Build table K[][] in bottom-up manner
    for i in range(1, n + 1):
        for w in range(1, capacity + 1):
            if weights[i - 1] <= w:
                include = profits[i - 1] + K[i - 1][w - weights[i - 1]]
                exclude = K[i - 1][w]
                K[i][w] = max(include, exclude)
            else:
                K[i][w] = K[i - 1][w]

    # The last cell contains the maximum profit
    return K[n][capacity]
```
12 **Combined Pseudocode (Key Steps + Bound Calculation) for Travelling salesman Problem**

```python
    # Travelling Salesman Problem using Branch and Bound

    function TSP_BnB(cost_matrix, start_node):
        n = number of cities
        best_cost = ∞
        best_path = []

        # Step 1: Compute initial lower bound using reduced cost matrix
        initial_bound = calculateBound(cost_matrix)
        root = (path = [start_node], cost = 0, bound = initial_bound, level = 0)
        priority_queue = [root]   # Nodes stored by ascending bound

        while priority_queue is not empty:
            # Step 2: Select node with least bound
            current = extract_min(priority_queue)

            # Step 3: Explore only if promising (bound < best_cost)
            if current.bound < best_cost:

                # Step 4: Expand to all unvisited cities
                for next_city in all unvisited cities from current.path:
                    new_path = current.path + [next_city]
                    new_cost = current.cost + cost(current.last_city, next_city)

                    # Step 5: Compute new lower bound for partial path
                    new_bound = new_cost + reducedCostEstimate(cost_matrix, new_path)

                    # Step 6: If all cities visited, complete the tour
                    if len(new_path) == n:
                        total_cost = new_cost + cost(next_city, start_node)
                        if total_cost < best_cost:
                            best_cost = total_cost
                            best_path = new_path + [start_node]

                    # Step 7: If promising, add new node to queue
                    elif new_bound < best_cost:
                        add (new_path, new_cost, new_bound) to priority_queue

        return best_path, best_cost


    # -------------------------------
    # Bound Calculation (Reduced Cost Matrix)
    # -------------------------------
    function calculateBound(cost_matrix):
        bound = 0
        reduced_matrix = copy(cost_matrix)

        # Step 1: Row Reduction
        for each row in reduced_matrix:
            min_val = minimum non-infinite value in row
            if min_val != ∞:
                subtract min_val from every element in that row
                bound += min_val

        # Step 2: Column Reduction
        for each column in reduced_matrix:
            min_val = minimum non-infinite value in column
            if min_val != ∞:
                subtract min_val from every element in that column
                bound += min_val

        return bound
```
13. **Floyd–Warshall Algorithm**
**Core Idea (One Sentence)**

The Floyd–Warshall algorithm computes the shortest paths between all pairs of vertices in a weighted graph by iteratively improving path estimates through each intermediate vertex.

**Pseudocode**
```python
    # Floyd–Warshall Algorithm to find All-Pairs Shortest Paths

    function FloydWarshall(Graph):
        n = number of vertices
        dist = Graph   # dist[i][j] = weight of edge i→j (∞ if no direct edge)

        for k in range(0, n):              # k is the intermediate vertex
            for i in range(0, n):          # i is the source vertex
                for j in range(0, n):      # j is the destination vertex
                    if dist[i][k] + dist[k][j] < dist[i][j]:
                        dist[i][j] = dist[i][k] + dist[k][j]

        return dist   # Final shortest path matrix

```

**DATE:05-11-2025**
