[← 1. About Me](1-about-me.md) · **2. Learning Journey** · [3. Technical Projects →](3-technical-projects.md)

# 2. My Learning Journey

A short timeline of turning points. Each one links to the evidence.

## Timeline

| When | Topic | Turning point | Evidence |
|---|---|---|---|
| Aug | Intro & intelligent agents (Ch. 1–2) | Learned to describe a problem with PEAS before thinking about code. | AI course work |
| Oct 14 | Python performance | *How* you measure decides the conclusion: one timing mistake turned a 94.3× NumPy speedup into 0.7× | [Python vs NumPy](../projects/python-performance/README.md) |
| Nov | Search (Ch. 3) | Formulation matters more than the algorithm: an infinite plane became 35 states | [PA3](../projects/pa3-search/README.md) |
| Nov 13 | Local search (Ch. 4) | Reproduced a textbook number (14% hill-climbing success; I got 12.9%) to check my setup before trusting new results | [Local Search](../projects/local-search/README.md) |
| Nov 13 | What counts as intelligence | Performance isn't proof of understanding, but an experiment can look *inside* a model (Li et al.'s Othello probe) | [Debate essay](../projects/intelligence-essay/README.md) |
| Nov 20 | Adversarial search (Ch. 5) | Hidden information: sample possible worlds, then search each one. One guessed world (K = 1) loses; 32 worlds win | [Domino AI](../projects/domino-ai/README.md) |
| Dec | Constraint satisfaction (Ch. 6) | A heuristic is only as good as the information it reads: MRV without inference cost 2,400× more than plain backtracking on the Zebra puzzle, because nothing pruned the domains it counts | [Zebra CSP](../projects/zebra-csp/README.md) |
| Dec | Logic, uncertainty, learning, responsible AI | Still ahead as of December 5, 2026; I'll add the turning points as we cover them | — |

## Then vs. now: one misconception I corrected

| | |
|---|---|
| **What I used to think** | Picking the right algorithm is the hard part of AI. BFS finds the shortest path. |
| **What I think now** | BFS minimizes the number of steps, not the cost. In PA3 it returned a path 20% longer than optimal. The real work is in formulating the problem and checking the result. |
| **Evidence of the change** | [PA3: six algorithms on Figure 3.31](../projects/pa3-search/README.md#six-algorithms-on-figure-331). BFS returned the path with the fewest segments (4), length 624.0, against the optimal 520.1 from uniform-cost and A\*. On 60 random scenes, only uniform-cost and A\* were always optimal. |


---
[← 1. About Me](1-about-me.md) · [3. Technical Projects →](3-technical-projects.md)
