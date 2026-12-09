[← Projects](../../pages/3-technical-projects.md) · [Home](../../README.md)

# Python vs NumPy: When Is Fast Actually Fast?

**ICOM5015 · Programming Assignment 1: "Is Python really slow?" · October 14, 2026**
**Course outcome:** **SO6** (Experimentation & engineering judgment)

| | |
|---|---|
| **Activity** | Group assignment (Group B, 4 members): technical report and video presentation |
| **My role** | I directed and oversaw all of the code: Claude drafted it under my direction, and I reviewed, tested and verified every part (see the Gen AI disclosure below). I ran all of the experiments. No teammate worked on the code; my teammates helped make the video. |
| **Tools** | Python, NumPy, `timeit`, Matplotlib, Google Colab |
| **Evidence** | [Technical report (Google Docs)](https://docs.google.com/document/d/1r7sW-YRro1-7DOcohjKzgmb6cqYfjBxoK3fAmtIHh_0/edit?tab=t.0) |

## 1. The problem
Python is often called "slow." We tested that claim on two operations, **element-wise vector multiplication** and **matrix multiplication**, comparing pure Python (lists and explicit loops) with NumPy (vectorized arrays). The questions:
- At what problem size does NumPy's advantage become measurable, then substantial?
- Is the advantage the same for both operations?
- Is NumPy ever *slower*?

**Hypothesis (written before running anything):**
- Both runtimes grow with problem size, but not at the same rate. In pure Python every element goes through the interpreter, so cost keeps growing. That growth is steepest for matrices, where the work grows as n³.
- NumPy has a **fixed per-call overhead** (checking arguments, picking data types, allocating the output). For tiny inputs that overhead should dominate, so NumPy may be slightly *slower*.
- As inputs grow, NumPy should pull ahead, more for matrices (delegated to optimized BLAS routines) than for vectors (limited by memory access), and the vector gain should **level off** for very large inputs.

## 2. Method
- **Sizes.** Vectors: n = 10, 100, 500, 1,000, 5,000. Matrices: n × n for n = 10, 25, 50, 100, 200, 300. The ranges differ because the operations scale differently: a 300 × 300 product already takes several seconds per call in pure Python.
- **Identical inputs.** All data are float64, generated outside the timed region with a fixed seed (`default_rng(42)`). The Python version gets the same values through `.tolist()`.
- **Timing.** Only the multiplication is timed, after one untimed warm-up call. `timeit.autorange()` picks how many calls make up each sample (at least about 0.2 s). Each sample is repeated 7 times, and we report the **median time per call**. The median resists occasional slow runs from background activity.
- **Correctness first.** Before timing each size, both outputs are compared: exact equality for vectors, `np.allclose` (rtol = 1e-5, atol = 1e-8) for matrices, because the triple loop sums in a different order than BLAS. A mismatch stops the experiment, so no timing was ever recorded for a wrong result.
- **Additional investigation.** We extended the sizes to vectors of 1 to 10⁶ elements and matrices from 1 × 1 to 200 × 200. Size was the independent variable. Data type, values, machine, session and timing method were held constant.

## 3. Results

### Baseline runs
All sizes passed the correctness check.

| | Smallest size | Largest size |
|---|---|---|
| Vector speedup | 1.6× at n = 10 | 12× at n = 100 → **97×** at n = 5,000 |
| Matrix speedup | 73× at n = 10 | **2,507×** at n = 300 (4.6 s in Python vs 1.8 ms in NumPy) |

NumPy's vector time stayed nearly flat at 1–2 µs up to n = 1,000, because its fixed overhead outweighed the actual computation. Pure Python grew roughly in proportion to n.

![Two log-log charts for element-wise vector multiplication: median runtime per call of pure Python and NumPy for n = 10 to 5,000, and NumPy's speedup, rising from about 1.6× to about 97×.](figures/vector-baseline.png)
![Two log-log charts for n × n matrix multiplication: median runtime per call of pure Python and NumPy for n = 10 to 300, and NumPy's speedup, rising from about 73× to about 2,500×.](figures/matrix-baseline.png)
*Baseline runs (median time per call, log scales). Pure Python's runtime grows steeply with n while NumPy's stays almost flat at first. The matrix speedup is far larger because the Python version does n³ multiplications in interpreted loops.*

### Speedup across problem sizes

![Log-log chart of NumPy speedup against problem size n from 1 to 1,000,000 for vector and matrix multiplication, with a dashed line at 1× (same speed).](figures/speedup-vs-size.png)
*Below the dashed line, NumPy is slower. That happens for the smallest inputs: 0.5–0.6× for vectors of 1–3 elements and 0.3× for a 1 × 1 matrix. Vector speedup peaks at 107.2× at n = 10,000 and falls to 46.3× at n = 10⁶. Matrix speedup peaks at 1,497× at n = 128 and falls to 748× at n = 200.*

- **Hypothesis confirmed:** NumPy *is* slower for the smallest inputs, and its advantage is much larger for matrices than for vectors.
- **Hypothesis partly confirmed:** the speedup doesn't grow forever. Both curves peak and then fall. We expected the vector gain to level off, but not to fall by half.

### Two methodology mistakes, reproduced on purpose

| Mistake | Correct speedup | Flawed speedup |
|---|---|---|
| No warm-up, single call (matrix, n = 100) | 1,265× | 22.9× |
| List-to-array conversion inside the timer (vector, n = 100,000) | 94.3× | **0.7×** (NumPy looks slower!) |

![Bar chart on a log scale comparing correct and flawed NumPy speedups: no warm-up for a 100 × 100 matrix (about 1,265× vs 23×), and list-to-array conversion inside the timer for a 100,000-element vector (about 94× vs 0.7×).](figures/methodology-errors.png)
*The same experiment measured two ways. Skipping the warm-up shrinks the matrix speedup about 55-fold. Timing the list-to-array conversion pushes the vector speedup below 1×, which reverses the conclusion.*

## 4. Why: technical analysis
- **Pure Python** pays interpreter overhead on every element: loop bookkeeping, list access, boxed float arithmetic. That costs O(n) for vectors and O(n³) for matrices with three nested loops.
- **NumPy** pays a fixed cost per call, then runs compiled code over contiguous float64 arrays. Matrix products go to an optimized BLAS routine.
- **So the gap comes from how the work is executed, not from "Python" itself.** That's why it is huge for matrices, modest for vectors, and reversed for tiny inputs.
- **The drop at large sizes** is probably memory access, data movement and cache behavior. We did *not* measure those, so this is a likely explanation, not a proven one.

## 5. Verifying a Gen AI claim
ChatGPT suggested that NumPy could be slower than pure Python for very small arrays because of fixed overhead. We didn't take that on trust; the problem-size sweep tested it. NumPy reached only about 0.5× at n = 3 and 107.2× at n = 10,000, which agrees with the claim. But we never measured the overhead directly, so we report the explanation as **plausible, not proven**.

## 6. What I learned
Python's arithmetic isn't slow; its per-element overhead is. More importantly, **the measurement setup can flip the conclusion**. The same code gave a 94.3× speedup or a 0.7× slowdown depending only on what was inside the timer. Since this assignment, I check what the timed region contains before trusting any number.

**Limitations:**
- One machine and one session, so environment variability remains.
- Only two operations were tested.
- The explanations for the fixed overhead and the large-size drop weren't measured directly.

## 7. Outcome connection
**SO6 (Experimentation and engineering judgment).** We wrote a hypothesis with specific predictions before measuring. We designed a controlled experiment: one independent variable (size), everything else held constant, a correctness gate before every timing, and medians over 7 repetitions. We then interpreted the data against the predictions, including one that held only partly (the speedup falls at large sizes). We also tested the methodology itself by reproducing two common timing mistakes and showing that one of them reverses the conclusion. **Where it stops:** one machine, two operations, and explanations that weren't measured directly.

## 8. Gen AI disclosure
I used Claude Sonnet (October 2026) to implement the code. I revised it and checked the result through a correctness gate before every timing (both implementations had to produce the same output). My own contribution was the hypothesis, the experiment design, and the interpretation of the results.

The submitted report also discloses ChatGPT and Claude for experimental-design discussion, code review, possible explanations for the results, and report preparation. The NumPy overhead claim in [Section 5](#5-verifying-a-gen-ai-claim) was checked by experiment.

## References
1. NumPy Developers, "NumPy documentation." https://numpy.org/doc/stable/
2. NumPy Developers, "What is NumPy?," *NumPy User Guide.* https://numpy.org/doc/stable/user/whatisnumpy.html
3. Python Software Foundation, "timeit: Measure execution time of small code snippets." https://docs.python.org/3/library/timeit.html
