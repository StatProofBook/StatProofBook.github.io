---
layout: proof
mathjax: true

author: "OpenAI Codex for apolmig"
date: 2026-11-30 10:07:00

title: "Optimal coordinate update for mean-field variational Bayes"
chapter: "General Theorems"
section: "Bayesian statistics"
topic: "Bayesian inference"
theorem: "Optimal mean-field coordinate update"

sources:
  - authors: "David M. Blei, Alp Kucukelbir and Jon D. McAuliffe"
    year: 2017
    title: "Variational inference: A review for statisticians"
    in: "Journal of the American Statistical Association"
    pages: "vol. 112, no. 518, section 2.4, eqs. 17-19"
    doi: "10.1080/01621459.2017.1285773"
    url: "https://arxiv.org/abs/1601.00670"
  - authors: "Christopher M. Bishop"
    year: 2006
    title: "Variational inference"
    in: "Pattern Recognition and Machine Learning"
    pages: "section 10.1.1, pp. 465-466"
    url: "https://www.microsoft.com/en-us/research/publication/pattern-recognition-machine-learning/"

proof_id: "P602"
shortcut: "vb-mfa"
username: "apolmig"
---


**Theorem:** Let $p(y,z)$ be a joint density for observations $y$ and latent blocks $z=(z_1,\ldots,z_m)$, with $0<p(y)<\infty$. In a [mean-field approximation](/D/mfa) write $q(z)=q_j(z_j)q_{-j}(z_{-j})$, where $q_{-j}$ is the fixed product of the other factors. Define

$$ \label{eq:vb-mfa-energy}
h_j(u)=\int q_{-j}(v)\log p(y,z_j=u,z_{-j}=v)\,\mathrm{d}v,\qquad
Z_j=\int e^{h_j(u)}\,\mathrm{d}u .
$$

Use counting measure for a discrete block. Assume the expectations exist, $0<Z_j<\infty$, and the expressions for the [variational free energy](/D/vblme) below are well defined and finite for the factors compared. Over all normalized densities for the free block, the unique maximizer, up to sets of measure zero, is

$$ \label{eq:vb-mfa-factor}
q_j^\star(u)=\frac{e^{h_j(u)}}{Z_j}.
$$

The improvement from replacing a current $q_j$ by $q_j^\star$ equals the [Kullback-Leibler divergence](/D/kl) from $q_j$ to $q_j^\star$.


**Proof:** For a trial factor $a$ on the free block, the [variational free energy](/P/fren-dec) is the expected log joint density minus the expected log trial density. Using the product and integrating out the other blocks gives

$$ \label{eq:vb-mfa-objective}
F[a q_{-j}]
=\int a(u)\bigl(h_j(u)-\log a(u)\bigr)\,\mathrm{d}u+C,\qquad
C=-\int q_{-j}(v)\log q_{-j}(v)\,\mathrm{d}v .
$$

The constant is independent of $a$. Substituting $\log q_j^\star=h_j-\log Z_j$ into \eqref{eq:vb-mfa-objective} gives

$$ \label{eq:vb-mfa-gap}
F[a q_{-j}]=C+\log Z_j-\mathrm{KL}(a\,\Vert\,q_j^\star).
$$

The [divergence is nonnegative](/P/kl-nonneg3) and vanishes exactly when the two normalized densities agree almost everywhere. Setting $a=q_j^\star$ in \eqref{eq:vb-mfa-gap} therefore gives the maximum. Subtracting the expression for $a=q_j$ gives the claimed improvement. Updating successive blocks this way makes the free energy nondecreasing. The maximizing factor depends on the current distributions of the other blocks.

For an example of this dependence, let a model frequency $r$ be uniform on $[0,1]$ and let an unobserved model label satisfy $m\mid r\sim\mathrm{Bernoulli}(r)$. Suppose both labels assign the same positive likelihood to the observation. Its marginal likelihood given $r$ is constant, so the exact posterior of $r$ remains uniform. Holding $q(m=1)=1/2$ fixed gives $h(r)=\frac12\log r+\frac12\log(1-r)+C_1$. The coordinate rule then gives $q^\star(r)=\mathrm{Beta}(3/2,3/2)$. Symmetry gives $\mathrm{E}[\log r]=\mathrm{E}[\log(1-r)]$ under this factor, so the update of $m$ returns $1/2$. The exact posterior variance is $1/12$, while the variance at this mean-field fixed point is $1/16$.
