[← 3. Technical Projects](3-technical-projects.md) · **4. Critical Thinking & Communication** · [5. Learning with Gen AI →](5-learning-with-genai.md)

# 4. Critical Thinking & Communication

Evidence for **CO3 → SO7** (acquiring new knowledge) and **CO4 → SO3** (communication).

## 4.1 Literature review (CO3 → SO7)
**Artifact:** [Is Artificial Intelligence Real Intelligence? A Debate and Literature Review](../projects/intelligence-essay/README.md) · November 13, 2026 · group essay and recorded debate

- **What I read and why:** six sources from philosophy, cognitive science and ML research (Searle, Puccetti, Harnad, Legg & Hutter, Bender & Koller, Li et al.) used to argue whether built systems can be genuinely intelligent. I argued Position A (intelligence is defined by function).
- **How I evaluated the claims:** sorted each source by kind of evidence: empirical, theoretical or philosophical. Only Li et al. (2023) is an experiment. Its *intervention* (editing the model's internal board and watching its moves change) is what separates a causal representation from a correlation a probe happens to find.
- **Source check:** re-reading for this portfolio, I found that the submitted essay's in-text citation numbers don't match its reference list, and that Turing and Chollet are cited but not listed. [Details](../projects/intelligence-essay/README.md).
- **What was new to me and how it connects to the course:** a learned model can *build* its own state representation. In PA3 and Domino, my team and I designed those representations by hand.
- **What I applied:** the debate's "check the process, not just the output" matches the verification in my projects (UCS/A\* agreement in PA3, the move-by-move engine check against OpenSpiel in Domino).
- **What I still want to learn:** I want to keep up with the Othello research, starting with follow-up papers such as Nanda et al. (2023), which found the board representation is linear when encoded as "mine/theirs".

## 4.2 Technical paper demonstration (CO4 → SO3)
**Artifact:** K. Li, A. K. Hopkins, D. Bau, F. Viégas, H. Pfister and M. Wattenberg, *Emergent world representations: Exploring a sequence model trained on a synthetic task*, ICLR 2023 · presented in **Round 5** of the [recorded debate (YouTube)](https://www.youtube.com/watch?v=sORd6XOfe7U) · November 2026 · [essay page](../projects/intelligence-essay/README.md)

> **Where this presentation happened:** I presented the paper live as **Round 5** of the graded six-round debate, which is the course's technical-paper presentation. The course had no separate paper-presentation assignment. The team's submitted essay records it in Section 2, under "The Othello Experiment: The Central Empirical Evidence" ("presented by Group A in Round 5"). The write-up below explains the paper in full, and the figure was added for this portfolio.

### The problem
Large language models are trained only to predict the next token. A common criticism (Bender & Koller, 2020) is that such a model learns **surface statistics** of sequences, not a model of the world those sequences describe. Li et al. test this in a setting where the "world" is fully known and can be checked: the board game Othello. The question is: *if a model only ever sees lists of moves, does it build an internal picture of the board, and does it use that picture to choose moves?*

### The method
1. **Train a sequence model on moves only.** *Othello-GPT* is an 8-layer GPT-style transformer trained to predict a legal next move from a sequence of previous moves (e.g. `F5, D6, C3, …`). It is never shown a board, the pieces, or the rules. The authors train it on a large synthetic dataset of random legal games and on a smaller dataset of championship games.
2. **Probe the activations (can the board be *read*?).** For each layer, they train small classifiers (*probes*) that take the model's hidden activations and predict the state of each of the 64 tiles: black, white or empty. If a probe succeeds, the board information is present inside the model. As a control, the same probes are trained on a randomly initialized (untrained) model.
3. **Intervene (is the board actually *used*?).** A probe can succeed by picking up a correlation the model never relies on. So the authors **edit** the activations, using the probe's gradients, until the probe reads a modified board (for example, one tile flipped). They then let the model continue and check whether its predicted next moves are the ones legal on the **edited** board rather than the original one.

![Two-step diagram. Step 1, Probe: a move sequence goes into Othello-GPT, which outputs a legal move; a probe reads the hidden activations and recovers the black/white/empty state of each tile. Step 2, Intervention: the internal board is edited by flipping one tile, and the model's predicted moves change to the ones legal on the edited board, showing the representation is causal, not just a correlation.](../projects/intelligence-essay/figures/othello-probe-intervention.svg)

*Figure: the probe and the intervention, drawn for this portfolio (simplified from Li et al., 2023).*

### The results
- **The model plays legally.** Othello-GPT almost always predicts legal moves, even for board positions it has never seen, so it is not memorizing games.
- **The board can be read, but not linearly.** Simple *linear* probes recover the board poorly; small *nonlinear* (two-layer MLP) probes recover it with low error, far better than the same probes on an untrained model. The board state is encoded in the activations, but in a nonlinear form.
- **Editing the board changes the moves.** After the intervention, the model's predicted moves match the legal moves of the edited board in the large majority of cases, including for edited positions that cannot occur in a real game. This is the key result: the internal board is part of how the model decides.
- **Latent saliency maps.** Using the intervention, the authors also show which tiles each prediction depends on; these match the tiles that matter under Othello's rules.

### The conclusions
- A model trained only on sequences **can develop an emergent world representation** (here, the board state) and uses it causally when making predictions. "Only surface statistics" is not the whole story, at least in this setting.
- **Limits:** Othello is a small, closed, synthetic world with fully known rules, so the result does not show the same thing happens for natural language. The probe needed to be nonlinear; a follow-up (Nanda et al., 2023) showed the board becomes *linearly* readable when encoded as "mine/theirs" instead of "black/white".
- **Why it mattered for the debate:** it was the only experiment among our six sources, and the intervention is what makes it evidence of an internal model rather than a correlation. It answered Position B's Round 2 demand to examine the internal process, not just the output.

### How I presented it
- **What I presented:** in Round 5 I explained the setup (moves only, no board), the probe result, and the intervention, and argued that the intervention is what makes the representation causal.
- **Audience and how I adapted:** the debate was for the team and the professor, so I avoided transformer details and focused on the logic of the experiment: *read* the board, then *edit* it and watch the moves change.
- **Figures I used:** none during the debate; it was spoken. The figure above was added for this portfolio, because a single diagram of the probe and the intervention makes the argument much easier to follow.
- **Questions I was asked and how I answered:** Position B accepted the result but argued that a game representation isn't understanding. I answered that in Round 2 they had asked us to look at the internal process instead of only the output, and this experiment does exactly that.
- **What I would do differently:** show the figure on screen and give one concrete edited-board example with the move that changed.


## 4.3 Other communication evidence
| Artifact | Type | What it shows |
|---|---|---|
| [PA3 video](https://youtu.be/eSlmu0yrgq4) | Recorded presentation | Explaining the six-algorithm comparison and the repeated-state experiment with the project's figures and tables |
| [Local Search video](https://www.youtube.com/watch?v=KD4to1a1cs0) | Recorded presentation | Presenting the 7,208-run comparison and the check against the textbook's published numbers |
| [Intelligence debate](https://www.youtube.com/watch?v=sORd6XOfe7U) | Recorded six-round debate | Arguing Position A live, presenting the Othello paper (Round 5, see 4.2) and answering rebuttals |


---
[← 3. Technical Projects](3-technical-projects.md) · [5. Learning with Gen AI →](5-learning-with-genai.md)
