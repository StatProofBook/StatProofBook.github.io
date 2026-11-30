---
layout: proof
mathjax: true

author: "OpenAI Codex for apolmig"
date: 2026-11-30 01:51:00

title: "Cochran's theorem for normal quadratic forms"
chapter: "Statistical Models"
section: "Univariate normal data"
topic: "Analysis of variance"
theorem: "Cochran's theorem"

sources:
  - authors: "W. G. Cochran"
    year: 1934
    title: "The distribution of quadratic forms in a normal system, with applications to the analysis of covariance"
    in: "Mathematical Proceedings of the Cambridge Philosophical Society"
    pages: "vol. 30, no. 2, pp. 178-191"
    doi: "10.1017/S0305004100016595"
    url: "https://doi.org/10.1017/S0305004100016595"

proof_id: "P584"
shortcut: "snorm-cochran"
username: "apolmig"
---


**Theorem:** Let $U$ have $n$ independent [standard normal](/D/snorm) entries. Let $B_1,\ldots,B_m$ be real symmetric $n\times n$ matrices of ranks $r_1,\ldots,r_m$ satisfying

$$ \label{eq:snorm-cochran-ranks}
\sum_{j=1}^{m} B_j=I_n,
\qquad \sum_{j=1}^{m} r_j=n.
$$

Then the quadratic forms $Q_j=U^\top B_j U$ are mutually [independent](/D/ind), and each $Q_j$ of positive rank has a [chi-squared distribution](/D/chi2) with $r_j$ degrees of freedom. A rank-zero matrix gives $Q_j=0$.

**Proof:** Write $V_j$ for the range of $B_j$. Every vector $v\in\mathbb{R}^n$ satisfies $v=\sum_j B_j v$, so the spaces $V_j$ together span $\mathbb{R}^n$. Their dimensions sum to $n$ by \eqref{eq:snorm-cochran-ranks}. Choosing a basis of each range therefore gives $n$ vectors that span $\mathbb{R}^n$. They form a basis, so the representation of a vector as a sum of elements of the respective ranges is unique.

For $v\in V_j$, one such representation puts $v$ in the $j$th range and zero in every other range. Comparing it with $v=\sum_i B_i v$ gives

$$ \label{eq:snorm-cochran-action}
B_jv=v,\qquad B_i v=0\quad(i\ne j).
$$

The ranges are also orthogonal. Indeed, for $u\in V_i$ and $v\in V_j$ with $i\ne j$, symmetry and \eqref{eq:snorm-cochran-action} give $u^\top v=(B_i u)^\top v=u^\top B_i v=0$.

Choose an orthonormal basis within each range and form the matrix $O$ with those basis vectors as columns. The preceding orthogonality makes $O$ an orthogonal matrix. By the [linear transformation rule for a multivariate normal vector](/P/mvn-ltt), $Z=O^\top U$ has mean zero and covariance $O^\top I_n O=I_n$. Its coordinates are therefore [independent](/P/mvn-ind) standard normal variables.

Let $J_j$ be the column indices belonging to $V_j$. By \eqref{eq:snorm-cochran-action}, $B_j$ keeps those basis vectors and sends all others to zero. In these coordinates,

$$ \label{eq:snorm-cochran-block}
Q_j=Z^\top (O^\top B_j O) Z=\sum_{\ell\in J_j} Z_\ell^2.
$$

This sum contains exactly $r_j$ independent squared standard normals and hence has the stated chi-squared law when $r_j>0$. The sets $J_j$ are disjoint, so the sums are mutually independent.
