---
layout: proof
mathjax: true

author: "Ljx000888"
date: 2026-12-02 16:21:00 +0800

title: "Conditional cell-count distribution in a binary contingency table"
chapter: "Statistical Models"
section: "Count data"
topic: "Binary contingency table"
theorem: "Conditional distribution given the margins"

sources:
  - authors: "Fisher, R. A."
    year: 1935
    title: "The Logic of Inductive Inference"
    in: "Journal of the Royal Statistical Society"
    pages: "vol. 98, no. 1"
    doi: "10.2307/2342435"

proof_id: "P607"
shortcut: "ct2x2-cond"
username: "Ljx000888"
---

**Theorem:** In a [$2\times2$ contingency table](/D/ct2x2), let $X$ and $Y$ be the first-column counts in two rows of fixed sizes $r$ and $s$, respectively, with $r,s\geq1$. Suppose independently $X\sim\mathrm{Bin}(r,p)$ and $Y\sim\mathrm{Bin}(s,q)$, where $0<p,q<1$. Write $\omega=p(1-q)/[q(1-p)]$ for the odds ratio. Given the observed first-column total $X+Y=c$, put $L=\max(0,c-s)$ and $U=\min(r,c)$. For $0\le c\le r+s$ and integer $L\le k\le U$,

$$
\Pr(X=k\mid X+Y=c)
=\frac{\binom{r}{k}\binom{s}{c-k}\omega^k}
{\displaystyle\sum_{j=L}^U\binom{r}{j}\binom{s}{c-j}\omega^j}.
$$

The probability is zero outside this range. Under equal success probabilities ($\omega=1$), the denominator reduces to $\binom{r+s}{c}$. This hypergeometric law is the conditional null distribution used in Fisher's exact test.

**Proof:** Once both margins are fixed, the four cells in row order must be $k,\ r-k,\ c-k,\ s-c+k$. Their nonnegativity gives precisely $L\le k\le U$. By independence and the binomial mass function, the joint probability of the two first-column counts on this event is

$$
\begin{aligned}
\Pr(X=k,Y=c-k)
&=\binom{r}{k}\binom{s}{c-k}
p^k(1-p)^{r-k}q^{c-k}(1-q)^{s-c+k}\\
&=(1-p)^r(1-q)^s\left(\frac{q}{1-q}\right)^c
\binom{r}{k}\binom{s}{c-k}\omega^k .
\end{aligned}
$$

The factor preceding the two binomial coefficients is positive and constant across feasible $k$. Summing the joint probability over these $k$ gives $\Pr(X+Y=c)$. Division cancels the common factor and yields the claimed conditional law.

When $\omega=1$, count the subsets of size $c$ of $r+s$ labeled objects. A subset containing $j$ of the first $r$ objects contains $c-j$ of the last $s$, so it contributes to exactly one term of the sum. Hence the sum is $\binom{r+s}{c}$. This also covers $c=0$ and $c=r+s$, where only one table is possible.

<!-- Contributor disclosure: This submission was prepared with AI assistance. -->
