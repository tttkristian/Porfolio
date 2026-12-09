[← 5. Learning with Gen AI](5-learning-with-genai.md) · **6. Lessons Learned** · [7. Professional Outlook →](7-professional-outlook.md)

# 6. Lessons Learned

## 6.1 A failed approach
**Self-play tuning that didn't pay off ([Domino AI](../projects/domino-ai/README.md), Section 10).**
Six versions of the heuristic were each accepted because they beat the previous one in self-play, but by margins of only 0.1–1.1 points. Those margins were inside the ≈ ±1 pt confidence interval of a 200-deal match, so none of them was distinguishable from noise. The final comparison confirmed this. Against the fixed original heuristic, the tuned incumbent was never better (−0.2 to −1.8 pts per hand across generations). In the 800-hand tournament, Heuristic-Tuned vs the original Heuristic came out at 49.9% wins [46.5, 53.4] and +0.15 ± 1.08 pts per hand, which is a dead heat. Against every other opponent it also performed about the same as the original: our AI beat both by an almost identical margin (+5.7 vs +6.1 pts). We conclude that the apparent progress was a *winner's curse*: if you keep the best of many noisy matches, it will look like it's improving even when nothing has changed. Small self-play wins are not evidence of real improvement. A challenger should be accepted only if it wins by a statistically significant margin in a large enough match, and progress should be checked against a fixed, held-out set of external opponents rather than only against the previous version.

## 6.2 A correction
**Measuring the wrong thing ([Python Performance](../projects/python-performance/README.md)).**
- Without a warm-up call, NumPy's matrix speedup looked like **22.9×** instead of **1,265×**.
- Timing the list-to-array conversion made NumPy look **slower** (0.7×) instead of **94.3×** faster.

**Lesson:** the timed region must contain only the operation under study. I now check the measurement setup before trusting any number. 

## 6.3 Another correction
**Repeated states ([PA3](../projects/pa3-search/README.md)).** Depth-first tree search on Missionaries and Cannibals never terminates; adding an explored set solved it in 11 expansions. This was my own bug, and I found and fixed it without consulting Gen AI.

## 6.4 Remaining limitations
- PA3 treats the robot as a point among static convex obstacles.
- Domino AI was tested against humans in only 22 hands with two players (me and Ricardo Roman), which is too few to show a significant difference.
- Python Performance ran on one machine with two operations; the explanations for NumPy's fixed overhead were never measured directly.
- The debate essay rests on mostly 1980–1990 sources and only one empirical study.

## 6.5 What I'd do differently
- **Accept an "improvement" only with a significance test** against a fixed, external set of opponents, not just the previous version (Domino self-play tuning).
- **Check the measurement setup before measuring**: the timed region holds only the operation under study (Python Performance).
- **Check every citation against the reference list before submitting**, especially when Gen AI drafted or merged the text (debate essay).

---
[← 5. Learning with Gen AI](5-learning-with-genai.md) · [7. Professional Outlook →](7-professional-outlook.md)
