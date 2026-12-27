# Fluctuation, fixation and clustering in the one-dimensional Axelrod model

**Zhouding Liu** · Preliminary Research Draft — Version 1.0 · December 28, 2026

[Read the paper (PDF)](Axelrod_Dichotomy.pdf) · [LaTeX source](Axelrod_Dichotomy.tex)

For the one-dimensional Axelrod model with independent uniform initial traits, the paper proves the conjecture on fluctuation and fixation posed by Nicolas Lanchier and Stylianos Scarlatos in [the introduction to their 2013 paper](https://arxiv.org/pdf/1301.0130#page=4), immediately after definitions (1)–(3).

## The dichotomy

An edge is a blockade when its two endpoints disagree on every feature. Write $b(F,q)$ for the probability that a given edge stays a blockade from some finite time onward. Theorem 1.1 gives exactly two possibilities for every $F,q \ge 2$.

| Permanent blockade density | Long-time behavior |
| --- | --- |
| $b=0$ | The system clusters. Every site changes on every feature infinitely often. Each finite interval spends arbitrarily long periods in every prescribed culture. |
| $b>0$ | The system fixates. Permanent blockades have positive spatial density, and the probability that two neighbors disagree tends to $b$. |

The proof tracks ancestral labels through copies, including copies that leave a trait unchanged. Proposition 2.3 identifies the survival probability of one label with $b$. Corollary 3.2 extends the dichotomy to spatially ergodic initial laws with nondegenerate feature marginals.

## A bound for many features

Theorem 1.2 gives a universal constant $C$ such that

$$
b(F,q) \le \frac{C}{\sqrt{1+\log_+(F/q^3)}}.
$$

In particular the limiting density vanishes as $F/q^3 \to \infty$. Proposition 4.2 compares finitely many features on bounded time intervals with independent voter models under a deterministic time change.

**Scope.** The separate [feature-threshold question](https://clopen.solutions/OP-00407/) asks whether $b(F,q)=0$ for every fixed $F>q \ge 3$. The paper leaves this question open.

## Original conjecture

N. Lanchier and S. Scarlatos, [*Fixation in the one-dimensional Axelrod model*](https://doi.org/10.1214/12-AAP910), *The Annals of Applied Probability* **23** (2013), 2538–2559, Section 1.

## Build and cite

Run `latexmk -pdf Axelrod_Dichotomy.tex` with a standard TeX Live installation. The bibliography is included in the source.

```bibtex
@unpublished{Liu2026Axelrod,
  author = {Liu, Zhouding},
  title  = {Fluctuation, fixation and clustering in the one-dimensional {Axelrod} model},
  year   = {2026},
  note   = {Preliminary Research Draft, Version 1.0},
  url    = {https://github.com/ffxrqyzby954-create/axelrod-dichotomy}
}
```
