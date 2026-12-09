[← Projects](../../pages/3-technical-projects.md) · [Home](../../README.md)

# The Zebra Puzzle as a Constraint Satisfaction Problem

**ICOM5015 · CSP Programming Assignment, AIMA Exercise 6.7 · December 2026**
**Course outcome:** CO1 → **SO1** (Problem solving) · **Also supports:** optional SO6 (Experimentation)

| | |
|---|---|
| **Activity** | Group programming assignment (Group B), Chapter 6: Constraint Satisfaction Problems |
| **My role** | I directed and oversaw all of the code: Claude drafted it under my direction, and I reviewed, tested and verified every part (see the Gen AI disclosure below). I ran all of the experiments. No teammate worked on the code. |
| **Tools** | Python, [aima-python](https://github.com/aimacode/aima-python) `aima.csp` (pinned to commit `f2b817e`), pandas, Matplotlib |
| **Evidence** | [Colab notebook](https://colab.research.google.com/drive/19nXJR2bxsg-pin2RwHaBXspFNzLgQ8Lc) (access restricted to UPR accounts) |

## 1. The problem
Five houses, each with a different color, nationality, candy, drink and pet, and 14 clues. The question is where the zebra lives and in which house people drink water. The assignment asks how the choice of **CSP representation** and **solver** changes the cost of finding the answer.

## 2. Decisions
- **Clues written once, as data.** All 14 clues are a single list of four kinds of relation: same house, fixed house, next to, and immediately right of. Every representation is built from that one list, so differences in the results come from the representation, not from a typo in one encoding.
- **Three exact representations of the same puzzle:**

  | Representation | Variables | Domain | Binary constraints | Search space |
  |---|---|---|---|---|
  | **A**: value → house (e.g. `Zebra = 5`) | 25 | houses 1–5 | 62 | 1.19 × 10¹⁶ |
  | **B**: (category, house) → value (e.g. `pet5 = Zebra`) | 25 | the 5 values of the category | 157 | 2.00 × 10¹⁵ |
  | **C**: house → 5-tuple (color, nation, candy, drink, pet) | 5 | up to 29 tuples after unary filtering | 62 | 3.22 × 10⁶ |

  The encodings are exact because every category is a permutation: each value appears in exactly one house. That is why a clue like "the Norwegian lives next to the blue house" can be written in B as a set of forbidden pairs without losing meaning.
- **Use the official algorithms instead of rewriting them.** `backtracking_search`, `mrv`, `forward_checking`, `mac` and `AC3` come from aima-python, so the comparison tests the representations and not my own implementation of each algorithm. aima's counters (`nassigns`, `nchecks`) give a machine-independent cost.
- **Five solvers × three representations:** plain backtracking (BT), BT+MRV, forward checking (FC), FC+MRV, and MAC+MRV. aima's `mrv` breaks ties at random, so each MRV configuration was run with 10 fixed seeds and reported as median and range: 108 runs in total.

## 3. Results and verification
**Answer:** the zebra lives in **house 5** (the Japanese), and water is drunk in **house 1** (the Norwegian).

**How I know it's right:**
- An independent checker confirms each category is a permutation and all 14 clues hold.
- A modified backtracking search that explores the whole tree found **exactly one solution** in each representation, identical in all three.
- aima-python's own `Zebra()` (the older version with cigarette brands instead of candies) gives the same zebra and water houses.
- All 108 experiment runs returned the correct solution.

![Two bar charts on a log scale: assignments and constraint checks to the first solution for BT, BT+MRV, FC, FC+MRV and MAC+MRV on representations A, B and C, with min–max error bars. BT+MRV is far above every other solver, about 271,000 assignments on A; every configuration with forward checking or MAC stays near 20–260 assignments.](figures/search-effort.png)
*Median search effort over seeds, with min–max range. Every solver with inference (FC, FC+MRV, MAC+MRV) stays within about 20–260 assignments in every representation. BT+MRV is the outlier.*

| Median cost (assignments / checks) | BT | BT+MRV | FC | FC+MRV | MAC+MRV |
|---|---|---|---|---|---|
| **A** | 113 / **920** | 270,927 / 4,421,476 | 257 / 2,258 | 83 / 984 | 40 / 1,649 |
| **B** | 265 / 4,860 | 7,104 / 196,220 | 115 / 2,113 | 77 / 1,585 | 51 / 4,344 |
| **C** | 286 / 19,069 | 115 / 9,005 | 226 / 2,417 | 46 / 1,593 | **20** / 1,599 |

**Arc consistency alone (AC-3 before any search)** removed 31 of 117 values in A, 11 of 109 in B and 39 of 110 in C, but it never fixed more than 3 variables. Search is still needed.

## 4. What I learned
- **MRV is not always better.** This was the most surprising result. Without inference, BT+MRV on representation A needed a median of about **271,000 assignments, 2,400 times more than plain BT**. Reading aima's code explained why: `mrv` counts the values left in `curr_domains`, and with `no_inference` nothing ever prunes them. After one assignment, 22 of 24 unassigned variables still report 5 legal values, so `mrv` picks almost at random and finds dead ends late. A heuristic is only as good as the information it reads.
- **Inference makes search reliable.** With forward checking or MAC, every representation was solved in 20–260 assignments and at most about 4,400 checks (medians).
- **The representation decides where the work happens.** C needs the fewest assignments because most clues become unary filters before search starts, but each check compares whole tuples and building the domains grows as 5ⁿ with n attributes. B needs 2.5 times as many constraints as A to say the same thing. I chose **A** as the best model: one short constraint per clue, it reads directly from the puzzle text, and it gave the cheapest run in the study (plain BT, 920 checks).
- **This connects to PA3:** once again, the formulation mattered as much as the algorithm.

**Limitations:** one small puzzle with a single solution, so the rankings may not hold on larger or harder CSPs. Times were measured on one machine, which is why I compare counters rather than milliseconds.

## 5. Outcome connection
**CO1 → SO1 (Problem solving).** I *formulated* the same problem three ways from one shared list of clues, *selected* among five solver configurations from aima-python, and *verified* the answer four independent ways (clue checker, full-tree solution count, aima's own `Zebra()`, and every experiment run). When the results contradicted what I expected (MRV hurting), I traced the cause in the library source instead of stopping at the number. **Where it stops:** one puzzle, solved by library algorithms rather than ones I implemented.

**Optional SO6 (Experimentation).** Fixed seeds for the random tie-breaking, medians and ranges over 10 seeds, machine-independent counters, and a pinned aima-python commit so the results can be reproduced.

## 6. Gen AI disclosure
I used Claude Opus 5 (December 2026) to draft the code in the notebook. I reviewed it and checked the result through the independent clue checker, the full-tree solution count in all three representations, the cross-check against aima-python's `Zebra()`, and the correctness check on all 108 runs. My own contribution was the choice of representations and experiments, and the interpretation of the results, including tracing the MRV result to aima's source code.

## References
- Russell, S., & Norvig, P. *Artificial Intelligence: A Modern Approach*, Ch. 6 (Exercise 6.7; Fig. 6.3 AC-3; Fig. 6.5 backtracking search).
- aimacode. *aima-python* [Computer software], commit f2b817e. https://github.com/aimacode/aima-python
