# Asymptotically Optimal Binary Linear Coverings

This repository contains the LaTeX manuscript for *Asymptotically Optimal Binary Linear Coverings*, which resolves Problem 40 of Ben Green's *100 Open Problems* in the negative by proving that the least asymptotic covering density $f(R)$ of binary linear codes equals $1$ at every fixed positive covering radius $R$.

## Main Results

- **Theorem 1.1:** For every positive integer $R$, $f(R) = 1$, and the minimum length $\ell_2(r,R)$ of a binary linear code of redundancy $r$ and covering radius $R$ satisfies
  $$\ell_2(r,R) \sim (R!\,2^r)^{1/R}, \qquad 2^{-r} B_R(\ell_2(r,R)) \to 1$$
  as $r \to \infty$, with an explicit quantitative error bound $O_R\bigl((\ln r)^{1+1/(4R-3)} r^{-1/(4R-3)}\bigr)$ for $R \ge 2$.
- **Corollary 1.2:** For every fixed $R \ge 1$, the set of subsequential limits of the optimal linear covering density $d_R(n)$ as $n \to \infty$ is $[1, 2]$.
- **Section 6–7 Extensions:** Exact optimal limiting densities under prescribed label/tag constraints (Theorem 6.1, Corollary 6.2) and under pathwidth and branchwidth restrictions on the parity-check matrix (Theorems 7.1 and 7.2, Corollary 7.3).

## Building the Manuscript

Compile `main.tex` using standard `pdflatex` (or `latexmk`):

```bash
pdflatex main.tex
pdflatex main.tex
```
