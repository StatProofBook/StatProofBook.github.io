---
layout: proof
mathjax: true

author: "Ljx000888"
date: 2026-12-02 16:21:00 +0800

title: "Aggregation and within-group proportions of a Dirichlet random vector"
chapter: "Probability Distributions"
section: "Multivariate continuous distributions"
topic: "Dirichlet distribution"
theorem: "Aggregation and within-group proportions"

sources:
  - authors: "Frigyik, B. A., Kapila, A. and Gupta, M. R."
    year: 2010
    title: "Introduction to the Dirichlet Distribution and Related Processes"
    in: "University of Washington, Department of Electrical Engineering"
    pages: "Technical Report UWEETR-2010-0006, sections 2.2 and 2.3"
    url: "https://mayagupta.org/publications/FrigyikKapilaGuptaIntroToDirichlet.pdf"

proof_id: "P608"
shortcut: "dir-agg"
username: "Ljx000888"
---

**Theorem:** Let $X=(X_1,\ldots,X_k)$ have a [Dirichlet distribution](/D/dir) with parameters $\alpha_i>0$. Partition its indices into $m\geq2$ nonempty groups $G_1,\ldots,G_m$. For group $j$ let

$$
A_j=\sum_{i\in G_j}\alpha_i,\qquad
T_j=\sum_{i\in G_j}X_i,\qquad
V_j=(X_i/T_j)_{i\in G_j}.
$$

Then $T=(T_1,\ldots,T_m)\sim\mathrm{Dir}(A_1,\ldots,A_m)$. The vectors $T,V_1,\ldots,V_m$ are mutually independent, and each $V_j$ has the Dirichlet law with parameters $(\alpha_i)_{i\in G_j}$. For a singleton group $V_j$ is the constant $(1)$. All ratios exist almost surely because every $X_i$ is positive almost surely.

**Proof:** First consider independent gamma variables $Z_1,\ldots,Z_h$ of shapes $b_1,\ldots,b_h$ and common rate one. For $h\geq2$, write $u=\sum_i Z_i$, $v_i=Z_i/u$, $v_h=1-\sum_{i<h}v_i$, and $b_+=\sum_i b_i$. In the change from $(v_1,\ldots,v_{h-1},u)$ to $(uv_1,\ldots,uv_h)$, factor $u$ from each of the first $h-1$ Jacobian columns. Adding the first $h-1$ rows to the last then leaves a triangular matrix with unit diagonal. Thus the absolute Jacobian is $u^{h-1}$. The transformed density is

$$
\frac{u^{b_+-1}e^{-u}}{\Gamma(b_+)}
\;\frac{\Gamma(b_+)}{\prod_i\Gamma(b_i)}
\prod_i v_i^{b_i-1}
$$

on the product of $u>0$ and the open simplex. The first factor is the gamma density with shape $b_+$ and rate one, and the second is the [Dirichlet density](/P/dir-pdf). Consequently the total and the vector of proportions are independent. For $h=1$, the total is the original gamma variable and the proportion is identically one.

Now take independent rate-one gamma variables $Z_i$ with shapes $\alpha_i$. The preceding calculation for the full set of indices lets us realize $X_i=Z_i/\sum_\ell Z_\ell$ in distribution. Apply the same calculation within each group: its total $U_j=\sum_{i\in G_j}Z_i$ has gamma shape $A_j$, and its proportions $V_j=(Z_i/U_j)_{i\in G_j}$ have the claimed law independently of $U_j$. Disjoint groups use independent variables, so the joint law of all group totals and proportions factors into these separate laws.

Finally the $U_j$ are themselves independent rate-one gamma variables. Applying the calculation once more gives $T=(U_j/\sum_\ell U_\ell)_{j=1}^m\sim\mathrm{Dir}(A_1,\ldots,A_m)$. Since $T$ uses only the group totals, it is independent of all within-group proportions, as asserted.

<!-- Contributor disclosure: This submission was prepared with AI assistance. -->
