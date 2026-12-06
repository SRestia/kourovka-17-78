# Kourovka Notebook Problem 17.78

**Affirmative answer.** For every prime p there is a finitely generated periodic group W whose variety strictly contains the product of the abelian-exponent-p and abelian varieties and is properly contained in the variety of all groups. Periodicity rules out a free subsemigroup. This answers O. Macedońska's 2010 question.

[English working paper (PDF)](paper/macedonska-17-78.pdf) · [LaTeX](paper/macedonska-17-78.tex) · [中文证明](docs/proof.zh.md) · [Review and sources](verification/review.md) · [Build](BUILD.md)

The starting group H comes from the known solution to Problem 17.79. The new step is to form the restricted wreath product of a cyclic group of order p with H and prove the variety containment. Shuo Zhang coordinated the AI-assisted work, Claude developed the proof, Gemini independently contributed the residual argument, and GPT reviewed the proof and prepared the English note. Project final review accepted the written proof. Lean formalization is deferred. External peer review is pending.
