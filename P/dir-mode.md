---
layout: proof
mathjax: true

author: "ns-fboucault"
date: 2026-11-30 03:46:00

title: "Mode of the Dirichlet distribution"
chapter: "Probability Distributions"
section: "Multivariate continuous distributions"
topic: "Dirichlet distribution"
theorem: "Mode"

sources:
  - authors: "Rai, Piyush"
    year: 2026
    title: "Parameter Estimation and Prediction in Probabilistic Models"
    in: "CS772A, Probabilistic Machine Learning, IIT Kanpur"
    pages: "slide 18 (joint mode)"
    url: "https://www.cse.iitk.ac.in/users/piyush/courses/pml_spring26/slides/CS772-Lec3-Spring26.pdf#page=18"
  - authors: "Frigyik, Bela A., Kapila, Amol and Gupta, Maya R."
    year: 2010
    title: "Introduction to the Dirichlet Distribution and Related Processes"
    in: "University of Washington technical report UWEETR-2010-0006"
    pages: "secs. 1.1 and 2.2.2 (density and beta marginals)"
    url: "https://mayagupta.org/publications/FrigyikKapilaGuptaIntroToDirichlet.pdf"

proof_id: "P596"
shortcut: "dir-mode"
username: "ns-fboucault"
---


**Theorem:** Let $X$ have a [Dirichlet distribution](/D/dir) with $k\ge 2$ concentrations $\alpha_i>1$, and put $\alpha_0=\sum_{i=1}^k\alpha_i$. Its standard joint density on the simplex has a unique mode $m$ in the relative interior, with coordinates

$$ \label{eq:dir-mode}
m_i=\frac{\alpha_i-1}{\alpha_0-k},\qquad i=1,\ldots,k .
$$


**Proof:** With respect to Lebesgue measure in the first $k-1$ coordinates, the [Dirichlet density](/P/dir-pdf) is proportional to $\prod_{i=1}^k x_i^{\alpha_i-1}$, where $x_k=1-\sum_{i=1}^{k-1}x_i$. Write $A=\alpha_0-k$. The proposed $m_i$ are positive and sum to one. For any interior point $x$, the weighted arithmetic-geometric mean inequality gives

$$ \label{eq:dir-mode-ratio}
\left(\frac{f(x)}{f(m)}\right)^{1/A}
=\prod_{i=1}^k\left(\frac{x_i}{m_i}\right)^{m_i}
\le \sum_{i=1}^k m_i\frac{x_i}{m_i}=1 .
$$

Equality requires all ratios $x_i/m_i$ to be equal. Their weighted average is one, so equality holds exactly at $x=m$. The density extends continuously to zero on the boundary because every exponent is positive. Thus $m$ uniquely maximizes the joint density over the simplex.

**Marginal modes.** Under the same hypotheses, $X_i$ has a beta distribution with shapes $\alpha_i$ and $\alpha_0-\alpha_i$. Its [marginal mode](/P/beta-mode) is $(\alpha_i-1)/(\alpha_0-2)$, which differs from $m_i$ whenever $k>2$.

**Boundary cases.** The boundary has zero measure in these coordinates, so the law leaves density values there unspecified. If all concentrations equal one, the standard density is constant throughout the interior. If the smallest concentration is one and the largest exceeds one, transferring mass from a coordinate with $\alpha_i=1$ to one with $\alpha_j>1$ increases the density. Its finite supremum is then approached only at the boundary. If $0<\alpha_i<1$ for any $i$, the interior density tends to infinity as $x_i$ tends to zero with the remaining coordinates tending to positive limits.
