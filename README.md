# Kourovka Notebook Problem 17.78

**Affirmative answer.** For every prime p there is a finitely generated periodic group W whose variety strictly contains the product of the abelian-exponent-p and abelian varieties and is properly contained in the variety of all groups. Periodicity rules out a free subsemigroup. This answers O. Macedońska's 2010 question.

> **Project difficulty · v1　72/120 · 4-medium**　No [v2 rating](https://github.com/SRestia/ai-for-math-research/blob/main/docs/scoring-v2.md) for this problem.

[English working paper (PDF)](paper/macedonska-17-78.pdf) · [LaTeX](paper/macedonska-17-78.tex) · [中文证明](docs/proof.zh.md) · [Review and sources](verification/review.md) · [Build](BUILD.md)

The starting group H comes from the known solution to Problem 17.79. The new step is to form the restricted wreath product of a cyclic group of order p with H and prove the variety containment. Shuo Zhang coordinated the AI-assisted work, Claude developed the proof, Gemini independently contributed the residual argument, and GPT reviewed the proof and prepared the English note. Project final review accepted the written proof. Lean formalization is deferred. External peer review is pending.

## Difficulty in our project

### Original rating and scale (v1)

Layers 3 and 4 retain their original ratings. See the [scope of v2](https://github.com/SRestia/ai-for-math-research/blob/main/docs/scoring-v2.md#覆盖范围).

In our project this problem is rated **72/120, layer 4-medium**.

**How we score.** The score rates the difficulty of the problem itself, as it stood before it was solved; it is not lowered by later tools (including our own methods) or by how quickly we solved it. It is subjective, with an error of about ±10. One AI model proposes the score and a model from another vendor challenges and adjusts it. The scale runs from 1 to 120 in six layers of 20 points, each split into low, medium and high thirds, with Millennium Prize problems at 120. Effort grows roughly by an order of magnitude per layer. Solved famous problems are placed by their difficulty before they were solved. Calibration points: Elizalde's Conjecture 6.2 ≈ 52 and Chen–Lin's Problem 6.2 ≈ 58.

| Layer | Score | Typical effort | Reference examples |
| --- | --- | --- | --- |
| 1 | 1–20 | Textbook exercises | — |
| 2 | 21–40 | Hours to days for a strong competitor | Hard olympiad problems |
| 3 (low / medium / high) | 41–47 / 48–53 / 54–60 | Weeks to months for a strong PhD student or an expert | Problems posed at the end of papers; problem-column and Kourovka-type problems |
| 4 (low / medium / high) | 61–67 / 68–73 / 74–80 | Months to years for experts, or large computations | R(4,5) = 25; nonexistence of a projective plane of order 10 |
| 5 (low / medium / high) | 81–87 / 88–93 / 94–100 | Open for decades; breakthroughs by top teams | Sensitivity conjecture; four colour theorem; bounded prime gaps |
| 6 (low / medium / high) | 101–107 / 108–113 / 114–120 | Central problems open for 50–100+ years up to Millennium level | Mordell conjecture; Fermat's Last Theorem; Poincaré conjecture |
