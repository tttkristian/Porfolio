[← Projects](../../pages/3-technical-projects.md) · [Home](../../README.md)

# Local Search on the 8-Puzzle and 8-Queens

**ICOM5015 · AIMA Exercise 4.4 · November 13, 2026**
**Course outcome:** CO1 → **SO1** · **Also supports:** SO6 (Experimentation)

| | |
|---|---|
| **Activity** | Group assignment (Group B), Chapter 4 |
| **My role** | I directed and oversaw all of the code: Claude drafted it under my direction, and I reviewed, tested and verified every part (see the Gen AI disclosure below). I ran all of the experiments. No teammate worked on the code; my teammates helped make the video. |
| **Tools** | Python, aima-python (`hill_climbing`, `simulated_annealing`, …), NumPy, pandas, Matplotlib |
| **Evidence** | [Project video (YouTube)](https://www.youtube.com/watch?v=KD4to1a1cs0) |

## 1. The problem
Compare four local-search algorithms on two problems: steepest-ascent hill climbing (HC), first-choice (FC), random-restart (RR) and simulated annealing (SA).

## 2. Decisions
- **Objective functions:** 8-puzzle maximizes −(Manhattan distance); 8-queens uses a complete-state formulation, since AIMA's version is incremental.
- **Ground truth:** BFS backwards from the goal gave the exact optimal cost for all **181,440** reachable 8-puzzle states. Checked against A\* and the solvability test.
- **Fair test set:** 8-puzzle instances stratified by optimal cost (1–31), then re-weighted to the true population. 1,000 random 8-queens boards.
- **SA schedule** tuned on separate tuning instances only.
- **Reproducibility:** each run gets its own seed derived from a CRC-32 hash, so results don't depend on run order.

## 3. Results and verification
7,208 runs in the main experiment.

| Success rate | HC | FC | RR | SA |
|---|---|---|---|---|
| 8-queens | 12.9% | 11.3% | **100%** | 97.9% |
| 8-puzzle (population-weighted) | 0.2% | 0.3% | **94.9%** | 75.0% |

**Validation against the textbook:** AIMA reports HC solves about 14% of 8-queens boards in about 4 steps. This experiment got **12.9%** and **4.19 steps**, which confirms the setup is correct.

**Something I didn't expect:** AIMA's `simulated_annealing` has no goal test. On the 8-puzzle it *visited* a goal in 98.5% of runs but *ended* at one in only 72.2%. It wandered away while the temperature was still high.

## 4. What I learned
- **Why plain hill climbing fails:** it stops at the first local maximum or plateau, so it solved only 12.9% of 8-queens boards and almost no 8-puzzles. Random restarts turn many independent short climbs into near-certain success (100% and 94.9%).
- **Reproduce a known number first.** Matching the textbook's 14% before running anything new told me the formulation and code were right, so I could trust the new results.
- **Read the library, not just its name.** AIMA's simulated annealing returns the *final* state, not the best one visited, which explains the gap between 98.5% and 72.2%.

## 5. Outcome connection
**CO1 → SO1 (Problem solving).** I formulated both problems as local search (objective functions, a complete-state 8-queens), built exact ground truth for all 181,440 puzzle states, and compared four algorithms on the same instances.
**SO6 (Experimentation).** The test set was stratified and re-weighted to the true population, the SA schedule was tuned on separate instances, every run was seeded, and the setup was validated against a published result before drawing conclusions. **Where it stops:** two small toy problems and one SA schedule family.

## 6. Gen AI disclosure
I used Claude Opus 5 (November 2026) to draft and test the code. I reviewed it and checked the result by reproducing the textbook's hill-climbing figure (14% vs. my 12.9%) and checking the ground truth against A\* and the solvability test. My own contribution was the experiment design and the interpretation of the results.
