[← 4. Critical Thinking](4-critical-thinking.md) · **5. Learning with Gen AI** · [6. Lessons Learned →](6-lessons-learned.md)

# 5. Learning with Gen AI

Gen AI use followed the syllabus and each assignment's rules. No AI was used in quizzes or exams.

## 5.1 How I used it

| Artifact | Tool & date | Purpose | What I kept, changed or rejected | How I verified |
|---|---|---|---|---|
| [Python Performance](../projects/python-performance/README.md) | Claude Sonnet and ChatGPT, Oct 2026 | Implementing the code; experimental-design discussion, code review and possible explanations for the results | Kept the code after revising it. Treated ChatGPT's "NumPy has fixed overhead" explanation as a hypothesis, not a fact | Correctness gate before every timing; the size sweep tested the overhead claim |
| [PA3 Search](../projects/pa3-search/README.md) | Claude, Nov 2026 | Planning the notebook structure, reviewing the finished notebook, drafting the Introduction and References | The problem formulations, search code, heuristic and experiments are mine | Every number re-checked against code output; heuristic properties checked by code, not taken on trust |
| [Local Search](../projects/local-search/README.md) | Claude Opus 5, Nov 2026 | Drafting and testing the code | Kept the drafted code only after reviewing it and checking its output against known results | Reproduced the textbook's hill-climbing figure (14%; I got 12.9%) before trusting any new result |
| [Debate essay](../projects/intelligence-essay/README.md) | Claude and ChatGPT, Nov 12, 2026 | Drafted Sections 2–4 from our debate transcript and our own Section 1 | Rejected drafted passages comparing animal brain size with AI that did not support the argument | Citation mismatches were missed before submission. I found them later by checking each in-text number against the reference list |
| [Zebra CSP](../projects/zebra-csp/README.md) | Claude Opus 5, Dec 2026 | Drafting the code in the notebook | Kept the drafted code after review; the choice of representations and the interpretation are mine | Independent clue checker, full-tree solution count (exactly 1 in every representation), cross-check with aima's `Zebra()`, all 108 runs correct |
| [Domino AI](../projects/domino-ai/README.md) | Claude Opus 5, Nov 2026 | Implementing the code in the notebook | Revised all of it | Our engine checked against OpenSpiel (0 mismatches in 67,198 moves); final results checked with a significance test |

## 5.2 Where the tool was wrong
**1. A drafted essay that contradicted itself ([debate essay](../projects/intelligence-essay/README.md)).** The tools drafted Sections 2–4 from our transcript. The first paragraph of Section 2 attributes Position B's claim to Position A, and when the drafts were merged, the in-text citation numbers stopped matching the reference list (Turing and Chollet are cited but never listed). None of this was caught before submission. I found it later by reading the essay against the transcript and checking every citation number by hand. **Lesson:** fluent text isn't checked text. Every citation needs a manual check.

**2. A plausible explanation I didn't accept on trust ([Python vs NumPy](../projects/python-performance/README.md#5-verifying-a-gen-ai-claim)).** ChatGPT said NumPy might be slower than pure Python on tiny arrays because of fixed per-call overhead. Our problem-size sweep agreed (0.5× at n = 3, 107.2× at n = 10,000). But we never measured the overhead itself, so the report calls the explanation *plausible, not proven*. The tool wasn't wrong here; the point is that its explanation went further than our evidence.


## 5.3 How my use changed
| Early in the semester | Now |
|---|---|
| Used the tools for explanations and design ideas, then tested the claims with experiments (PA1, October). | The tools write more of the code, so I build an **independent check** into every project before trusting a result: an external referee (OpenSpiel), a published number to reproduce (the textbook's 14%), or a correctness gate before every measurement. |
| Accepted drafted text if it read well (debate essay, November 12). | Check drafted writing against the source material and every citation by hand. The essay errors were my reason to start. |

## 5.4 Disclosure template I use
Every project page ends with a disclosure in this form:
> I used [tool/model, date] to [purpose] in [part of this artifact]. I revised [changes], rejected [issue], and checked the result through [tests/sources/reasoning]. My own contribution was [specific work].

Example (general use across the course): *I used Claude (Fall 2026) to create templates for my reports and Google Colab notebooks. I revised the changes it made, rejected others, and checked every reported number against my own code output. The problem formulations, experiments and conclusions are my own work.*

---
[← 4. Critical Thinking](4-critical-thinking.md) · [6. Lessons Learned →](6-lessons-learned.md)
