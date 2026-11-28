# Decision Mathematics 1 — Authoring Plan

> **Status:** Planning phase · 6 chapters · 12 PDFs to produce  
> **Standard:** 10 exam-standard archetypes per chapter. D1 is **diagram-intensive** throughout — every chapter requires accurate network/graph TikZ drawings. Henry.K authorship.

---

## Chapter Overview

| Ch | Topic | Diagram Priority | Difficulty |
|---|---|---|---|
| 1 | Algorithms & Complexity | ★★☆☆☆ | ★★☆☆☆ |
| 2 | Graphs and Networks | ★★★★☆ | ★★★☆☆ |
| 3 | Algorithms on Networks | ★★★★★ | ★★★★☆ |
| 4 | Route Inspection | ★★★★☆ | ★★★☆☆ |
| 5 | Critical Path Analysis | ★★★★★ | ★★★★★ |
| 6 | Linear Programming | ★★★★☆ | ★★★★☆ |

> [!IMPORTANT]
> D1 is fundamentally different from CP1/CP2/FP1. Almost every question requires a **hand-constructed graph, network, or feasible region diagram**. The TikZ `\usetikzlibrary{graphs,graphdrawing}` and node/edge constructions will be used extensively. Diagrams must have exact weighted edges, labelled nodes, and clear working shown in tables.

---

## Chapter-by-Chapter Breakdown

### Ch 1 · Algorithms & Complexity
**Subtopics:** Big-$\mathcal{O}$ notation · Bubble sort · Quick sort · Bin packing (First-fit, First-fit decreasing, Full-bin)

**Archetypes:**
- **A (Q1–3):** Bubble sort — trace through a list step by step; count comparisons/swaps; state final sorted list
- **B (Q4–6):** Quick sort — pivot selection, partitioning, recursive structure; bin packing — apply FFD to a given list of items and bin capacities
- **C (Q7–10):** Big-$\mathcal{O}$ analysis — classify sorting algorithms; compare efficiencies; full bin packing with upper/lower bound argument; combined algorithm questions

**TikZ diagrams:**
- Bubble sort pass visualisation (before/after each pass, highlighted swaps)
- Bin packing diagram — bins as rectangles with items stacked

---

### Ch 2 · Graphs and Networks
**Subtopics:** Graph terminology · Planar graphs · Euler's formula $V+F-E=2$ · Hamiltonian vs Eulerian

**Archetypes:**
- **A (Q1–3):** Identifying graph properties — valency, connected/disconnected, bipartite, complete $K_n$; drawing $K_4$, $K_{3,3}$
- **B (Q4–6):** Eulerian/semi-Eulerian conditions (all/exactly two odd vertices); Hamiltonian cycle existence; planarity — applying Euler's formula
- **C (Q7–10):** Proving $K_5$ and $K_{3,3}$ are non-planar; constructing graph from degree sequence; traversability problems

**TikZ diagrams (HIGH priority):**
- Labelled graphs with weighted or unweighted edges ($K_4$, $K_{3,3}$, bipartite, etc.)
- Planar graph with faces labelled, applying $V+F-E=2$

---

### Ch 3 · Algorithms on Networks
**Subtopics:** Kruskal's algorithm · Prim's algorithm (graphic & matrix) · Dijkstra's shortest path

**Archetypes:**
- **A (Q1–3):** Kruskal's algorithm — trace on a weighted graph, state MST edges in order selected, draw final tree
- **B (Q4–6):** Prim's algorithm — both graphic and matrix (tabular) forms; Dijkstra's algorithm — full working table with permanent/temporary labels
- **C (Q7–10):** Comparing Kruskal vs Prim on the same graph; proving a spanning tree is minimum; Dijkstra on a larger network; finding shortest path and its length

**TikZ diagrams (VERY HIGH priority):**
- Weighted network graph with 6–8 nodes and edges (clear labels)
- Minimum spanning tree highlighted on the original graph
- Dijkstra working table alongside the network diagram
- Step-by-step Kruskal progression (which edges added at each step)

---

### Ch 4 · Route Inspection (Chinese Postman Problem)
**Subtopics:** Finding odd-valency vertices · Pairing odd vertices · Minimum weight matching · Finding minimum traversable route

**Archetypes:**
- **A (Q1–3):** Identify odd-valency vertices in a network; list all pairings; find shortest path between each pair using inspection
- **B (Q4–6):** Determine minimum weight pairing; calculate total route length; state which edges are repeated
- **C (Q7–10):** Directed route inspection; networks with more than 4 odd vertices; contextual (roads/routes) problems with constraints; finding optimal start/end vertex

**TikZ diagrams:**
- Labelled weighted network with odd vertices highlighted
- Optimal route shown on graph with repeated edges marked (double lines)

---

### Ch 5 · Critical Path Analysis (CPA)
**Subtopics:** Activity networks · Precedence tables · Dummy activities · Forward/backward pass · Float · Gantt charts

**Archetypes:**
- **A (Q1–3):** Construct activity network from precedence table; identify need for dummy activities (uniqueness and dependency dummies); label activities, durations, nodes
- **B (Q4–6):** Forward pass (earliest event times); backward pass (latest event times); identify critical path; calculate total float for each activity
- **C (Q7–10):** Draw cascade (Gantt) chart from float values; resource levelling — schedule activities to minimise peak worker demand; analyse effect of activity delays on project completion

**TikZ diagrams (VERY HIGH priority):**
- Activity-on-arc network with numbered nodes, forward/backward pass values, and dummy activities shown as dashed arcs
- Gantt chart drawn as a horizontal bar chart with float shown as hatching
- Resource histogram before and after levelling

---

### Ch 6 · Linear Programming
**Subtopics:** Formulating constraints · Drawing feasible regions · Objective line method · Vertex testing · Integer solutions

**Archetypes:**
- **A (Q1–3):** Formulate LP problem from a written context (2 variables, 3–4 constraints); draw feasible region with all constraint lines labelled
- **B (Q4–6):** Objective line method — draw family of lines, identify optimal vertex; vertex testing method — evaluate objective at each corner; state optimal solution
- **C (Q7–10):** Integer programming — find optimal integer solution near the LP optimum; maximising and minimising; contextual problems with interpretation; sensitivity analysis (changing objective coefficients)

**TikZ/pgfplots diagrams (HIGH priority):**
- Feasible region plotted on $xy$-axes with all constraint lines, shaded feasible region, labelled vertices
- Objective line drawn through feasible region at optimal value
- Integer solution lattice points shown within feasible region

---

## Production Order

| Order | Chapters | Reason |
|---|---|---|
| 1st | Ch 1 · Algorithms & Complexity | Lightest diagrams — sorting traces and bins |
| 1st | Ch 6 · Linear Programming | pgfplots-based — standard graph plotting |
| 2nd | Ch 2 · Graphs and Networks | Foundation for Chs 3 & 4 |
| 2nd | Ch 4 · Route Inspection | Builds directly on Ch 2 graph knowledge |
| 3rd | Ch 3 · Algorithms on Networks | Most complex network diagrams (Dijkstra, MST) |
| Last | Ch 5 · Critical Path Analysis | Hardest overall — activity networks + Gantt charts |

---

## D1-Specific LaTeX Notes

D1 requires some additional LaTeX tools not used in CP1/CP2/FP1:

```latex
% Network graphs
\usetikzlibrary{positioning, shapes.geometric}

% Dijkstra working table
\usepackage{tabularx, multirow}

% Gantt chart
\usepackage{pgfgantt}  % or manual TikZ bars

% Resource histogram
\usepackage{pgfplots}  % bar chart mode
```

> Every problem sheet question must be accompanied by a pre-drawn network or graph that the student works on — the diagram is part of the question, not just illustrative.

---

## Marks Structure (per chapter)

| Section | Questions | Marks per Q | Total |
|---|---|---|---|
| A — Procedural | Q1–3 | 4–5 | ~14 |
| B — Analysis | Q4–6 | 5–6 | ~17 |
| C — Multi-step | Q7–10 | 7–8 | ~30 |
| **Total** | **10** | — | **~65** |
