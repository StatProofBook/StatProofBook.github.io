---
layout: proof
mathjax: true

author: "kaito41418-ux (AI-assisted)"
affiliation: ""
e_mail: ""
date: 2026-12-02 10:42:00

title: "Joint moments and joint cumulants"
chapter: "General Theorems"
section: "Probability theory"
topic: "Other probability functions"
theorem: "Moment–cumulant relations"

sources:
  - authors: "Peter McCullagh"
    year: 1987
    title: "Tensor Methods in Statistics"
    in: "Monographs on Statistics and Applied Probability"
    pages: "section 2.3.4 and p. 76"
    url: "https://www.stat.uchicago.edu/~pmcc/tensorbook/DoverEdition.pdf"

proof_id: "P611"
shortcut: "cum-mom"
username: "kaito41418-ux"
---

**Theorem:** Let $X_1,\ldots,X_n$ be real [random variables](/D/rvar) with $\mathrm{E}|X_j|^n<\infty$ for every $j$, where $n\geq1$. For each nonempty subset $S$ of $\{1,\ldots,n\}$, write $m_S=\mathrm{E}\prod_{j\in S}X_j$, let $\kappa_S$ be the joint cumulant of the variables indexed by $S$, and let $\Pi(S)$ denote the set of partitions of $S$ into nonempty blocks. Then

$$ \label{eq:cum-mom}
m_S=\sum_{\pi\in\Pi(S)}\prod_{B\in\pi}\kappa_B,
\qquad
\kappa_S=\sum_{\pi\in\Pi(S)}(-1)^{|\pi|-1}(|\pi|-1)!
                 \prod_{B\in\pi}m_B .
$$

For example, the partitions of $\{1,2\}$ give $\kappa_{\{1,2\}}=\mathrm{E}(X_1X_2)-\mathrm{E}(X_1)\mathrm{E}(X_2)$, the [covariance](/D/cov). The variables may also coincide.

**Proof:** Write $t_B=\prod_{j\in B}t_j$ and perform polynomial arithmetic with $t_j^2=0$ for each $j$. Thus $t_A t_B$ vanishes if $A$ and $B$ overlap and equals $t_{A\cup B}$ otherwise. Introduce the polynomial

$$ \label{eq:cum-mom-polynomial}
M(t)=\mathrm{E}\prod_{j=1}^{n}(1+t_jX_j)
    =1+\sum_{\varnothing\ne B\subseteq\{1,\ldots,n\}} m_B t_B .
$$

The coefficient of $t_B$ in $K(t)=\log M(t)$ is $\kappa_B$. To see why this also holds when positive exponential moments do not exist, let $\phi(u)=\mathrm{E}\exp(i\sum_j u_jX_j)$ be the joint characteristic function. Hölder's inequality makes every mixed product in \eqref{eq:cum-mom-polynomial} integrable. Differentiation under the expectation gives $\partial_B\phi(0)=i^{|B|}m_B$, where $\partial_B$ differentiates once in each coordinate indexed by $B$. The logarithm with $\log\phi(0)=0$ is defined near zero by continuity. Its squarefree Taylor coefficients are consequently those of $\log M(iu)$, since terms containing a squared variable cannot contribute to a squarefree coefficient. By the characteristic-function definition, $\kappa_B=i^{-|B|}\partial_B\log\phi(0)$.

Now $M=\exp K$. In the coefficient of $t_S$ in $K^k$, only ordered lists of $k$ disjoint nonempty blocks with union $S$ contribute. Each partition with $k$ blocks occurs $k!$ times. The factor $1/k!$ in the exponential cancels these orderings and yields the first identity in \eqref{eq:cum-mom}.

For the inverse relation, expand $K=\sum_{k=1}^n(-1)^{k-1}(M-1)^k/k$. This series terminates because every monomial of degree greater than $n$ contains a squared variable. Each $k$-block partition now contributes its product of moments with coefficient $(-1)^{k-1}k!/k$. Summing the contributions gives the second identity.
