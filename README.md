# Asymptotically Optimal Binary Linear Coverings

> **Negative resolution of Problem 40 of Ben Green's *100 Open Problems***: the least asymptotic covering density $f(R)$ of binary linear codes equals $1$ at every fixed positive covering radius $R$.

**[Read / Download the Full Paper (PDF)](./main.pdf)** · **[LaTeX Source (`main.tex`)](./main.tex)**

---

## Abstract

In Problem 40 of *100 Open Problems*, Ben Green asked whether the least asymptotic covering density $f(R)$ of binary linear codes at fixed covering radius $R$ tends to infinity as $R \to \infty$. We settle this problem in the negative by proving that $f(R) = 1$ for every positive integer $R$. More precisely, we show that the minimum length $\ell_2(r,R)$ of a binary linear code of redundancy $r$ and covering radius $R$ satisfies

$$\ell_2(r,R) \sim (R!\,2^r)^{1/R}, \qquad 2^{-r} B_R(\ell_2(r,R)) \longrightarrow 1 \qquad (r \to \infty),$$

with an explicit quantitative error bound of $O_R\bigl((\ln r)^{1 + 1/(4R-3)} r^{-1/(4R-3)}\bigr)$ for $R \ge 2$. Equivalently, this determines the asymptotic minimum size $s_2(r-1, R-1)$ of $(R-1)$-saturating sets in the projective space $\operatorname{PG}(r-1,2)$.

As a consequence, for every fixed $R \ge 1$, the set of subsequential limits of the optimal binary linear covering density $d_R(n)$ as $n \to \infty$ is the interval $[1,2]$. Our construction first produces a random parity-check list in which every syndrome admits $Q+1$ pairwise disjoint representations of size $R$, and then lifts each column to a block of columns so that the $Q+1$ representations of each syndrome cover the $Q+1$ hyperplanes through a common codimension-two subspace over $\mathbb{F}_Q$. We further extend the construction to determine the exact optimal limiting densities under prescribed label and tag constraints, as well as under pathwidth and branchwidth restrictions on the parity-check matrix.

---

## Main Results

- **Theorem 1.1 (Green's Problem 40 & Quantitative Asymptotics):** For every integer $R \ge 1$, $f(R) = 1$, and as $r \to \infty$ through all integers with $R$ fixed,
  $$\ell_2(r,R) \sim (R!\,2^r)^{1/R}, \qquad 2^{-r} B_R(\ell_2(r,R)) \to 1,$$
  with relative/absolute error $O_R\bigl((\ln r)^{1 + 1/(4R-3)} r^{-1/(4R-3)}\bigr)$ for $R \ge 2$.
- **Corollary 1.2 (Subsequential Limits at Prescribed Lengths):** For every fixed $R \ge 1$, the set of subsequential limits of $d_R(n)$ as $n \to \infty$ is $[1, 2]$. For arbitrary (not necessarily linear) sets of centers, the minimum density has $\liminf = 1$ and $\limsup \le 2$.
- **Theorem 6.1 & Corollary 6.2 (Prescribed Labels and Tags):** Exact optimal limiting covering density $1/(|T|P)$ under arbitrary finite label, tag, and permutation-invariant representation constraints, including $(1 - c^{1-R})^{-1}$ for $c$-class mixed representations.
- **Theorem 7.1 (Rank-Deficit Pathwidth):** Exact optimal limiting density subject to $\operatorname{pw}(H) < r$: $+\infty$ for $R = 1$, $(1 - 3^{-R})^{-1}$ for even $R$, and $(1 - 3^{1-R})^{-1}$ for odd $R \ge 3$.
- **Theorem 7.2 & Corollary 7.3 (Logarithmic Pathwidth and Branchwidth):** Exact characterization of $\mathcal{D}_{\mathrm{path}}(R,w) = p_{R,\lfloor w \rfloor}^{-1}$ and $\mathcal{D}_{\mathrm{tree}}(R,w) = \beta_{R,\lfloor w \rfloor}^{-1}$ for all $w \ge 1$ (and $+\infty$ for $0 \le w < 1$).

---

## Repository Structure

| File | Description |
| :--- | :--- |
| [`main.pdf`](./main.pdf) | Compiled PDF manuscript |
| [`main.tex`](./main.tex) | Complete LaTeX source (8 sections + references) |
| [`CITATION.cff`](./CITATION.cff) | Machine-readable citation metadata (CFF 1.2.0) |
| [`LICENSE`](./LICENSE) | Creative Commons Attribution 4.0 International (CC BY 4.0) |

### Section Overview

1. **Section 1 — Introduction:** Problem background, Green's Problem 40, related work, statement of Theorem 1.1 and Corollary 1.2, proof overview, and notation.
2. **Section 2 — Preliminaries:** Parity-check formulation, exact seeds, field-extension lifting (Lemma 2.1, Proposition 2.2), and McDiarmid's bounded differences inequality (Lemma 2.4).
3. **Section 3 — Disjoint Representations:** Random prefix construction with $Q+1$ disjoint size-$R$ representations per syndrome (Lemma 3.1) and why unstructured random codes fail (Proposition 3.2).
4. **Section 4 — Simultaneous Hyperplane Lift:** Lifting each prefix column to a block of $S$ columns covering $Q+1$ hyperplanes over $\mathbb{F}_Q$ simultaneously across all syndromes (Lemma 4.1).
5. **Section 5 — Proof of Theorem 1.1 and Corollary 1.2:** Main proof, quantitative error estimate, projective interpretation for saturating sets in $\operatorname{PG}(r-1,2)$, and subsequential limits.
6. **Section 6 — Prescribed Labels and Sums:** Generalization to tag and label constraints (Theorem 6.1, Corollary 6.2).
7. **Section 7 — Restrictions on the Check Matrix:** Sharp limiting densities under pathwidth and branchwidth constraints (Theorems 7.1 and 7.2, Corollary 7.3).
8. **Section 8 — Concluding Remarks:** Open quantitative and structural questions.

---

## Building from Source

Compile [`main.tex`](./main.tex) with `pdflatex`, `latexmk`, or `tectonic`:

```bash
pdflatex main.tex
pdflatex main.tex
# or:
tectonic main.tex
```

## Citation

If you use or reference this manuscript, you can also use GitHub's **"Cite this repository"** button or the BibTeX entry below:

```bibtex
@misc{green-problem-40-binary-linear-coverings,
  title        = {Asymptotically Optimal Binary Linear Coverings},
  year         = {2026},
  howpublished = {\url{https://github.com/Jz-zzz123/Green-open-problem-40}},
  note         = {Preprint manuscript}
}
```

## License

This work is licensed under a [Creative Commons Attribution 4.0 International License (CC BY 4.0)](./LICENSE).
