[← 7. Professional Outlook](7-professional-outlook.md) · **ABET Self-Assessment** · [Home](../README.md)

# ABET Self-Assessment

Evidence for the four official course outcomes and their ABET Student Outcomes, plus optional outcomes where my work supports them. I don't claim full attainment; each row explains what the evidence shows and where it stops.

## CO1–CO4

| CO → SO | Artifact | Specific evidence | Reflection on my performance |
|---|---|---|---|
| **CO1 → SO1** Problem solving | [PA3 Search](../projects/pa3-search/README.md), [Zebra CSP](../projects/zebra-csp/README.md) | PA3: reformulated an infinite state space as a 35-state graph; compared 6 algorithms on 60 scenes; verified with automated checks. Zebra: three CSP formulations of the same clues, five solvers, answer verified four ways, an unexpected MRV result traced to the library source | **Strength:** formulation and verification (UCS/A\* agreement on all 60 scenes, admissibility checked in code). **Limitation:** point robot, static convex obstacles; I also found that aima's BFS goal test makes its expansion counts look smaller. **Next:** include graph-construction time in fair run-time comparisons. |
| **CO2 → SO2** Design | [Domino AI](../projects/domino-ai/README.md) | Compared approaches before choosing PIMC; model selection by league; tested against specs (rules match OpenSpiel, decision time) | **Strength:** every requirement was checked with evidence (0 rule mismatches, ≈ 80 ms per decision, p ≈ 10⁻¹⁵ vs. Heuristic). **Limitation:** the human evaluation is only 22 hands with two players, too few for a significant result; economic considerations are limited to compute cost, and societal/safety impact is minimal for a game agent. |
| **CO3 → SO7** New knowledge | [Intelligence debate essay](../projects/intelligence-essay/README.md) | Six sources classified as empirical, theoretical or philosophical, with each one's limits stated; the Othello result connected to representation and verification in PA3 and Domino; citation errors found when re-checking | Most sources are from 1980–1990, and the team shared one reading list. Next, I'll read a recent follow-up (Nanda et al., 2023) on my own. |
| **CO4 → SO3** Communication | [PA3 video](https://youtu.be/eSlmu0yrgq4), [debate video](https://www.youtube.com/watch?v=sORd6XOfe7U) (my Round 5 presentation of Li et al., 2023) | PA3: six-algorithm comparison presented with path figures and tables. Debate: explained the Othello probe-and-intervention experiment live and answered Position B's rebuttal by tying it to their own Round 2 argument. Written explanation of the paper (problem, method, results, conclusions) with a probe-and-intervention diagram in [Critical Thinking 4.2](4-critical-thinking.md#42-technical-paper-demonstration-co4--so3). | **Strength:** answered a live objection with the opponents' own criterion. **Limitation:** the live presentation had no figure, so the intervention idea was harder to follow; I added the diagram afterward for this portfolio. **Next:** show one diagram on screen for every key experiment I present. |

## Optional: where my work supports other outcomes

| SO | Artifact | Evidence | Reflection |
|---|---|---|---|
| **SO6** Experimentation | [Local Search](../projects/local-search/README.md), [Python Performance](../projects/python-performance/README.md), [Zebra CSP](../projects/zebra-csp/README.md) | Seeded runs, machine-independent cost counters, 95% confidence intervals, validation against textbook figures; controlled timing mistakes | Reproducing a known number (the textbook's 14%) before trusting new results became my habit. Limitation: Python Performance ran on one machine and two operations. |
| **SO4** Ethics & responsibility | [Learning with Gen AI](5-learning-with-genai.md) | Per-artifact disclosure and verification | AI-drafted essay text with wrong citations went out unchecked; I found the errors later and disclose them openly. I now check every drafted claim and citation myself. |
| **SO5** Teamwork | [Debate essay](../projects/intelligence-essay/README.md) | The team split into two subgroups arguing opposite positions, then wrote a joint synthesis; I wrote the debate descriptions and the Conclusion | Arguing against teammates sharpened both positions. The shared reading list limited each side's independent research. |

---
[← 7. Professional Outlook](7-professional-outlook.md) · [Home](../README.md)
