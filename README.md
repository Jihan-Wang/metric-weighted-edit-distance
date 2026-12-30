# Metric-Weighted Edit Distance

**[An Almost-Linear Approximation Scheme for Weighted Edit Distance over Arbitrary Metrics](paper/main.pdf)**

Jihan Wang

[LaTeX source](tex/main.tex) · [Figures](tex/graphs.tex) · [Bibliography](tex/ref.bib) · [October 2026 version](https://github.com/Jihan-Wang/metric-weighted-edit-distance/blob/f2129093b8bcdfa154a662f22b0debc1ff109798/paper/main.pdf)

The manuscript gives a randomized algorithm that lists the matched positions of an alignment in order and returns its exact cost. Edit costs come from a metric on the alphabet and a gap symbol. The ratio between positive costs can be arbitrarily large.

## Main result

Let $`N \ge 2`$ be the total input length and let $`D`$ be the minimum alignment cost. Fix $`c>0`$ and $`0<\zeta<1/2`$. For every $`\varepsilon\ge (\log_2(N+2))^{-\zeta}`$, Theorem 1.1 gives an alignment of cost $`\widehat D`$ such that

```math
\Pr\bigl[D \le \widehat D \le (1+\varepsilon)D\bigr] \ge 1-N^{-c}.
```

Every run takes $`N^{1+o(1)}`$ time, uses polylogarithmic working space and draws $`O(\log N)`$ fair random bits. These bounds include writing the alignment and computing its cost. If $`D=0`$, the algorithm always returns zero.

The model assumes read-only input, sequential output, constant-time metric queries and exact real arithmetic. Section 3 also gives the word RAM formulation for word-sized integer costs.

## Reading the paper

- Section 2 gives a technical overview. Section 4 states the partition problem that connects the two parts of the proof.
- Part I reduces weighted alignment to ordered partitions and recovers an alignment from the cuts. Section 9 gives lower bounds on metric queries and random bits.
- Part II adapts the refinement method of [OpenAI's unit-cost scheme](https://github.com/openai/math/blob/main/preprints/An-Almost-Linear-Approximation-Scheme-for-Edit-Distance-September-24-2026/paper.pdf) to find the cuts. Sections 15 and 16 account for the target scans, running time and working space.

The [companion reading guide](paper/rewrite.pdf) explains the unit-cost scheme in OpenAI's catalogue family 121. This repository is independent of OpenAI.

## Building the manuscript

With pdfLaTeX, BibTeX and latexmk installed, run the following commands from the repository root. Keep all three source files together.

```sh
cd tex
latexmk -pdf -interaction=nonstopmode -halt-on-error -file-line-error main.tex
```

The build produces `tex/main.pdf`. The [published PDF](paper/main.pdf) is in `paper/`.

## Related work

- [Das, Kipouridis, and Kociumaka, Metric Weighted Edit Distance](https://arxiv.org/abs/2609.20796v1)
- [Mader, Tavasoli, and Wang, A Strongly Subquadratic Approximation for Weighted Edit Distance over Arbitrary Metrics](https://arxiv.org/abs/2609.14873v1)

## Corrections and discussion

Reports of proof issues and suggestions for improving the exposition are welcome. Please identify the document version, section and exact claim. Include the missing implication or a counterexample when possible.
