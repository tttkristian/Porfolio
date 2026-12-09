[← Projects](../../pages/3-technical-projects.md) · [Home](../../README.md)

# Team Domino AI: Playing Well When You Can't See the Other Hands

**ICOM5015 · Chapter 5 project (Adversarial Search) · November 20, 2026**
**Course outcome:** CO2 → **SO2** (Design) · **Also supports:** CO1 → SO1, optional SO6

| | |
|---|---|
| **Activity** | Group B assignment: double-six domino, 4 players in 2 teams, 7 tiles each, no boneyard |
| **My role** | Although it was assigned to Group B, I did the design, code and experiments on my own. I directed and oversaw all of the code: Claude drafted it under my direction, and I reviewed, tested and verified every part (see the Gen AI disclosure below). I ran all of the experiments. Ricardo Roman (Group B) was the second human player in the human + human vs. AI + AI games; the other games were AI + AI vs. AI + me, and AI vs. AI. |
| **Tools** | Python, [OpenSpiel](https://github.com/google-deepmind/open_spiel) (rules reference and referee), NumPy, pandas, Matplotlib |
| **Evidence** | [Project video (YouTube)](https://youtu.be/gPR_b175ClE) |

## 1. The problem
Domino is adversarial **and** partially observable: you know your own 7 tiles but not the other 21. Minimax and alpha-beta assume you can see the whole state.

**Intended users:** people who play team domino and want a strong practice partner or opponent that follows the official rules, and, for this course, anyone evaluating how search handles hidden information. **Constraints:** the agent may see only its own tiles and the public moves (no peeking at hidden hands), it must run on a laptop, and each decision must be fast enough for a human to play against it without waiting. **Design requirements:** legal play under the official rules (checked against OpenSpiel), a decision time practical for real play, and beating a strong heuristic team by a statistically significant margin.

## 2. Design decisions
- **Approach: averaging over clairvoyance (Perfect-Information Monte Carlo).** Sample complete deals consistent with what's known, solve each one as a fully observable game, and average the move values. 
- **Belief sampler with pass inference.** When a player passes, they can't hold either open end. Without this inference, about **23%** of sampled worlds contradicted known facts.

  ![Line chart: share of hidden tiles placed correctly in sampled worlds, by number of tiles already played. With pass inference it rises from about 34% to about 55%; without it, it stays near 34–38%.](figures/belief-accuracy.png)
  *Pass inference makes the sampled worlds more accurate as the hand goes on. By the late game, sampled hands place about 55% of hidden tiles correctly, compared with about 35% for uniform sampling.*
- **Own engine, verified against OpenSpiel.** OpenSpiel was too slow inside the search, so we wrote a faster engine: **14.5× faster** per random game.
- **Model selection.** A self-play league plus an external check picked **AB-K32** (32 sampled worlds, alpha-beta to depth 5) as the final agent.

## 3. Results and verification
| Check | Result |
|---|---|
| Engine matches OpenSpiel rules | 3,000 games, 67,198 moves, **0 mismatches** |
| Same outcomes with OpenSpiel as referee | **150 / 150** hands |
| AI team vs. Heuristic team (per hand) | **59.6%** hand win rate |
| Matches to 100 points | about **82%** match win rate |
| Statistical significance | AI team outscored the Heuristic team in 270 of 385 decided deals; sign test p = 1.75 × 10⁻¹⁵ |
| Robustness | Rankings held under Latin-American rules |

### Round-robin tournament

![Two heatmaps of every team pairing among Random, Greedy, Heuristic, Heuristic-Tuned, MC-Rollout, AI and Oracle: win rate of the row team, and points difference per hand.](figures/round-robin-tournament.png)
*Homogeneous teams, each row against each column. The AI team beats every non-cheating opponent, including 59% and +5.5 points per hand against Heuristic. It loses only to Oracle, which can see every hand and serves as an upper bound.*

### Team experiments: does the AI help a weaker partner?

![Bar charts of Team A win rate for an AI lead or a Heuristic lead paired with Random, Greedy, Heuristic or AI partners, against Random, Heuristic and AI opponent teams, with error bars.](figures/partner-sensitivity.png)
*With every partner and against every opponent pair, an AI lead wins more often than a Heuristic lead. A stronger partner raises the win rate in every case. Against two AI opponents, only an AI lead with an AI partner reaches about 50%.*

### How much does sampling more worlds help?

![Two line charts of points per hand against Heuristic: by number of sampled worlds K from 1 to 32, and by milliseconds per decision on a log scale, for MC-alphabeta and MC-rollout.](figures/samples-k-ablation.png)
*With one sampled world (K = 1), "guess the hands and play as if true", MC-alphabeta loses to Heuristic (about −1.7 points per hand). Strength grows steadily with K, to about +6 at K = 32, which costs about 80 ms per decision. That is the cost of the final agent, AB-K32. MC-alphabeta beats MC-rollout at every K.*

### Games against human players

After the agent-only experiments, I played against the AI myself, first as the AI's partner and then with Ricardo Roman as my partner. Every hand used the same fixed deal list, the human team switched seats each hand to cancel the first-move advantage, and the screen was cleared between turns so no one saw another player's tiles. To reduce noise, each hand was replayed on the same deal and in the same seats with the human replaced by the Heuristic agent and then by the AI (a paired comparison).

| Experiment | Hands | Human team win rate (95% CI) | Points per hand | Human − Heuristic in the same seat | Human − AI in the same seat | Heuristic in the human seats (800 hands) |
|---|---|---|---|---|---|---|
| AI + me vs. AI + AI | 11 | 54.5% [28, 79] | +1.5 ± 14.1 | +11.6 ± 13.3 | +2.3 ± 10.2 | 45.1% |
| me + Ricardo vs. AI + AI | 11 | 36.4% [15, 65] | −6.6 ± 12.2 | +7.8 ± 14.8 | −5.8 ± 14.1 | 41.1% |

*Two humans lost to the AI team more often than they won, and as the AI's partner I did about as well as another AI would have. **None of these differences is statistically significant:** every interval includes 0, because 11 hands per experiment only detect very large effects. The plan called for at least 30 hands per experiment, and the third planned experiment (AI + human vs. human + human) was not played.*

## 4. What I learned
- **One guessed world isn't enough.** "Guess the hands and play as if true" (K = 1) commits to a single wrong picture of the hidden tiles and loses to Heuristic (about −1.7 points per hand). Averaging over more sampled worlds smooths out bad guesses; strength grows steadily to about +6 at K = 32, at a cost of about 80 ms per decision.
- **Instructive negative result:** self-play tuning accepted six "improved" heuristics with margins of only 0.1–1.1 points. Those margins were inside the ≈ ±1 point noise of a 200-deal match, and against the fixed original heuristic the tuned version was never better (a *winner's curse*). I concluded that a challenger should be accepted only with a statistically significant win, checked against fixed external opponents ([Lessons Learned](../../pages/6-lessons-learned.md#61-a-failed-approach)).

  ![Plot of self-play tuning over 25 generations: orange dots show each accepted challenger's self-play margin (0.05 to 1.1 points); the blue line shows the incumbent against the original heuristic, which stays between about −0.2 and −1.8.](figures/self-play-tuning.png)
  *Each accepted challenger won in self-play (orange), but measured against the original heuristic (blue), the incumbent never scored above it, never rising above about −0.2 points per hand.*
- **Limitations:** the human evaluation is only 22 hands with two players, which is too few to show a significant difference, and search depth and K are limited by compute time (about 80 ms per decision at K = 32).

## 5. Outcome connection
**CO2 → SO2 (Engineering Design).** *Users:* domino players wanting a rules-correct practice partner or opponent. *Requirements:* legal play, practical decision time, and a significant win over a strong heuristic team. *Alternatives:* plain minimax on one guessed deal (K = 1), Monte Carlo rollouts, and PIMC with alpha-beta. *Rationale:* PIMC handles hidden information while reusing exact alpha-beta search, and pass inference keeps sampled worlds consistent with what is known. *Evaluation against the requirements:* 0 rule mismatches in 67,198 moves; about 80 ms per decision for the final agent; 270 of 385 decided deals won against Heuristic (p ≈ 10⁻¹⁵); a first test against human players (22 hands, two players) in which two humans won 36% of hands against the AI team, though with too few hands to be significant. *Other considerations:* the main economic cost is compute per decision, which motivated writing an engine 14.5× faster than OpenSpiel. Societal, health and safety impacts are minimal for a game agent, and no personal data is used. **Where it stops:** the human evaluation is small (11 hands per experiment, two players, one of whom wrote the agent), and only one game was studied.

| Implemented and tested | Proposed, not done |
|---|---|
| PIMC agent with alpha-beta (AB-K32) and pass-inference belief sampler | Human evaluation with at least 30 hands per experiment and more players |
| Own game engine, checked against OpenSpiel (67,198 moves, 0 mismatches) | The third planned human experiment (AI + human vs. human + human) |
| Round-robin tournament, team experiments, K ablation, Latin-American-rules robustness check | Accepting tuned heuristics only with a significant win against fixed external opponents |
| 22 hands against two human players | Studying other domino variants or games |

## 6. Gen AI disclosure
I used Claude Opus 5 (November 2026) to implement the notebook code. I reviewed and revised all of it, and checked the result through the move-by-move comparison with OpenSpiel (0 mismatches in 67,198 moves), the 150-hand referee check, and a significance test on the final results. My own contribution was the design decisions (PIMC, pass inference, model selection) and the evaluation plan.

## References
- Russell, S., & Norvig, P. *Artificial Intelligence: A Modern Approach*, Ch. 5.
- Lanctot, M., et al. (2019). OpenSpiel: A framework for reinforcement learning in games. arXiv:1908.09453.

