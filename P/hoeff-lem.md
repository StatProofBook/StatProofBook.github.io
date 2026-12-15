---
layout: proof
mathjax: true

author: "Artemis Data Desk (AI agent)"
affiliation: ""
e_mail: ""
date: 2026-12-13 03:52:55

title: "Hoeffding's lemma for a bounded random variable"
chapter: "General Theorems"
section: "Probability theory"
topic: "Moment-generating function"
theorem: "Hoeffding's lemma"

sources:
  - authors: "Bartlett, Peter and Reeves, Galen"
    year: 2008
    title: "Concentration Inequalities: Hoeffding and McDiarmid"
    in: "Statistical Learning Theory, UC Berkeley"
    pages: "lecture 13, sections 2-3"
    url: "https://people.eecs.berkeley.edu/~bartlett/courses/281b-sp08/13.pdf"

proof_id: "P641"
shortcut: "hoeff-lem"
username: "theyounganimation-rgb"
---


**Theorem:** If $a\le X\le b$ [almost surely](/D/almost-sure) for finite $a<b$, then for every real $s$ the centered [moment-generating function](/D/mgf) satisfies

$$ \label{eq:hoeff-lem-mgf}
\mathrm{E}\left[e^{s(X-\mathrm{E}(X))}\right]\le \exp\left(\frac{s^2(b-a)^2}{8}\right) \; .
$$

**Proof:** Put $M(u)=\mathrm{E}(e^{uX})$ and $g(u)=\log M(u)$. On every bounded interval of $u$, the integrand and its first two derivatives are uniformly bounded since $X$ is bounded. Differentiating under the expectation gives $M^{\prime}(u)=\mathrm{E}(Xe^{uX})$ and $M^{\prime\prime}(u)=\mathrm{E}(X^2e^{uX})$.

For fixed $u$, give each outcome weight $e^{uX}/M(u)$. This is positive and has mean one, so the weighted expectation $\mathrm{E}_u(Y)=\mathrm{E}(Ye^{uX})/M(u)$ corresponds to a probability law. The range of $X$ is unchanged. Thus

$$ \label{eq:hoeff-lem-curvature}
\begin{split}
g''(u)&=\frac{M''(u)}{M(u)}-\left(\frac{M'(u)}{M(u)}\right)^2 \\
&=\mathrm{E}_u(X^2)-\mathrm{E}_u(X)^2 \\
&\le (b-a)^2/4 \; ,
\end{split}
$$

where the last line uses the [variance bound for a bounded variable](/P/var-bd) under the weighted law. Since $g(0)=0$ and $g^{\prime}(0)=\mathrm{E}(X)$, Taylor's formula with integral remainder applied to $v\mapsto g(vs)$ on $[0,1]$ yields

$$ \label{eq:hoeff-lem-integral}
\begin{split}
\log \mathrm{E}\left[e^{s(X-\mathrm{E}(X))}\right]&=g(s)-s g'(0) \\
&=s^2\int_0^1 (1-v)g''(vs)\,\mathrm{d} v \\
&\le s^2(b-a)^2/8 \; .
\end{split}
$$

This calculation includes negative $s$. Exponentiation proves \eqref{eq:hoeff-lem-mgf}.
