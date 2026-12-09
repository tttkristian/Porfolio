[← 2. Learning Journey](2-learning-journey.md) · **3. Technical Projects** · [4. Critical Thinking →](4-critical-thinking.md)

# 3. Selected Technical Projects

Five projects that show range: classical search, local search, adversarial search under hidden information, constraint satisfaction, and experimental methodology. All five were Group B assignments. I wrote the PA3 code myself; in the other four, Claude drafted the code under my direction and I reviewed, tested and verified all of it. I ran every experiment. Teammates helped make the videos, and Ricardo Roman was the second human player in the Domino AI human vs. AI games. Each project page follows the same artifact card: **problem → decisions → results & verification → reflection → outcome connection → Gen AI disclosure**.

---

### [Team Domino AI](../projects/domino-ai/README.md)
**Ch. 5, Adversarial search · November 20, 2026 · Group B · My role: directed and verified all of the Claude-drafted code and ran the experiments; Ricardo Roman played as the second human in the human vs. AI games**
A 2-vs-2 domino agent that samples possible hidden hands (Monte Carlo) and solves each with alpha-beta search. Evaluated in a round-robin tournament, team experiments, ablations and robustness tests.
**Headline result:** the AI team outscored a strong heuristic team in 270 of 385 decided deals (sign test p ≈ 10⁻¹⁵). Our own engine matched OpenSpiel's rules over 67,198 moves with 0 mismatches.
**Outcomes:** CO2 → SO2 (design), CO1 → SO1 · optional SO6

### [Search: Robot Paths & River Crossings](../projects/pa3-search/README.md)
**Ch. 3, Search · November 2026 · Group B · My role: wrote all the code and ran the experiments**
Reformulated a continuous robot-navigation problem as a 35-state visibility graph, compared six search algorithms on 60 random scenes, and showed why repeated-state checking is essential.
**Headline result:** A\* was optimal in 60 of 60 scenes and expanded about 15× fewer nodes than uniform-cost with 30 obstacles. Without an explored set, depth-first search never finished Missionaries and Cannibals.
**Outcomes:** CO1 → SO1, CO4 → SO3

### [Local Search on 8-Puzzle & 8-Queens](../projects/local-search/README.md)
**Ch. 4, Local search · November 13, 2026 · Group B · My role: directed and verified all of the Claude-drafted code and ran the experiments**
7,208 seeded runs comparing hill climbing, first-choice, random-restart and simulated annealing, validated against the textbook's published figures.
**Headline result:** random-restart solved 100% of 8-queens boards and 94.9% of 8-puzzles. Reproducing the textbook's 14% hill-climbing success rate (I got 12.9%) confirmed the setup was correct.
**Outcomes:** CO1 → SO1 · optional SO6

### [The Zebra Puzzle as a CSP](../projects/zebra-csp/README.md)
**Ch. 6, Constraint satisfaction · December 2026 · Group B · My role: directed and verified all of the Claude-drafted code and ran the experiments**
Encoded the same 14 clues in three exact CSP representations and compared five aima-python solvers (BT, BT+MRV, FC, FC+MRV, MAC+MRV) over 108 seeded runs.
**Headline result:** the answer (zebra in house 5, water in house 1) was verified four independent ways, including a full-tree count showing exactly one solution. MRV *without* inference cost 2,400× more assignments than plain backtracking; I traced why in aima's source code.
**Outcomes:** CO1 → SO1 · optional SO6

### [Python vs NumPy Performance](../projects/python-performance/README.md)
**Programming Assignment 1 · October 14, 2026 · Group B · My role: directed and verified all of the Claude-drafted code and ran the experiments**
Measured when NumPy beats pure Python and reproduced two common timing mistakes to show how much they distort the conclusion.
**Headline result:** NumPy is *slower* on tiny inputs (0.3× for a 1 × 1 matrix) but 2,507× faster on 300 × 300 matrices. Timing the data conversion turns a 94.3× speedup into 0.7×.
**Outcomes:** optional SO6

---
[← 2. Learning Journey](2-learning-journey.md) · [4. Critical Thinking →](4-critical-thinking.md)
