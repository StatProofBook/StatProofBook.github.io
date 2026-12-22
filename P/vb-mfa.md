---
layout: proof
mathjax: true

author: "apolmig"
affiliation: ""
e_mail: ""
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

proof_id: "P599"
shortcut: "vb-mfa"
username: "apolmig"
---


**Theorem:** Let $p(y,z)$ be a joint density for observations $y$ and latent blocks $z=(z_1,\ldots,z_m)$, with $0\lt p(y)\lt\infty$. Write $u=z_j$, $v=z_{-j}$ and $p(y,u,v)=p(y,z)$. In a [mean-field approximation](/D/mfa), fix $b(v)=\prod_{k\neq j} q_k(z_k)$. Define

$$ \label{eq:vb-mfa-energy}
h_j(u)=\int b(v)\ln p(y,u,v)\,\mathrm{d}v,\qquad
Z_j=\int\exp[h_j(u)]\,\mathrm{d}u .
$$

Use counting measure for discrete blocks. Suppose $0\lt Z_j\lt\infty$ and that the log joint and both log factors are absolutely integrable under each product density compared, including the candidate below. Among normalized factors satisfying these conditions the unique maximizer of the [variational free energy](/P/fren-dec), up to null sets, is

$$ \label{eq:vb-mfa-factor}
q_j^\star(u)=\frac{\exp[h_j(u)]}{Z_j}.
$$

The gain from replacing $q_j$ by $q_j^\star$ is the [Kullback-Leibler divergence](/D/kl) from $q_j$ to $q_j^\star$.


**Proof:** Use natural logarithms and the joint-density form of the free energy,

$$ \label{eq:vb-mfa-start}
\mathrm{F}[q]=\int q(z)\ln\frac{p(y,z)}{q(z)}\,\mathrm{d}z .
$$

For a trial factor $a(u)$ set $q(z)=a(u)b(v)$. Both factors integrate to one. Splitting the logarithm on the support of $q$ and integrating first over the variables absent from each log factor gives

$$ \label{eq:vb-mfa-objective}
\begin{split}
\mathrm{F}[ab]
&=\iint a(u)b(v)\ln\frac{p(y,u,v)}{a(u)b(v)}\,\mathrm{d}v\,\mathrm{d}u\\
&=\iint a(u)b(v)\left[\ln p(y,u,v)-\ln a(u)-\ln b(v)\right]
\,\mathrm{d}v\,\mathrm{d}u\\
&=\int a(u)\left[\int b(v)\ln p(y,u,v)\,\mathrm{d}v\right]\mathrm{d}u\\
&\quad-\int a(u)\ln a(u)\left[\int b(v)\,\mathrm{d}v\right]\mathrm{d}u\\
&\quad-\int b(v)\ln b(v)\left[\int a(u)\,\mathrm{d}u\right]\mathrm{d}v\\
&=\int a(u)[h_j(u)-\ln a(u)]\,\mathrm{d}u+C ,
\end{split}
$$

where $C=-\int b(v)\ln b(v)\,\mathrm{d}v$ is independent of $a$. The stated integrability justifies Fubini's theorem and makes $h_j$ finite almost everywhere under $a$. On this set $\ln q_j^\star(u)=h_j(u)-\ln Z_j$. Substitution gives

$$ \label{eq:vb-mfa-gap}
\begin{split}
\mathrm{F}[ab]
&= C+\int a(u)[\ln q_j^\star(u)+\ln Z_j-\ln a(u)]\,\mathrm{d}u\\
&= C+\ln Z_j\int a(u)\,\mathrm{d}u
-\int a(u)\ln\frac{a(u)}{q_j^\star(u)}\,\mathrm{d}u\\
&= C+\ln Z_j-\mathrm{KL}[a\Vert q_j^\star].
\end{split}
$$

The [divergence is nonnegative](/P/kl-nonneg3) and is zero exactly when the two densities agree almost everywhere. Setting $a=q_j^\star$ therefore attains the maximum. In particular,

$$ \label{eq:vb-mfa-gain}
\begin{split}
\mathrm{F}[q_j^\star b]-\mathrm{F}[q_j b]
&=C+\ln Z_j-\left(C+\ln Z_j-\mathrm{KL}[q_j\Vert q_j^\star]\right)\\
&=\mathrm{KL}[q_j\Vert q_j^\star]\geq0 .
\end{split}
$$

**Example.** Let $r$ be uniform on $[0,1]$ and let a latent label $L$ be Bernoulli with parameter $r$. If both labels give the observation the same positive likelihood $c$ independent of $r$, then $p(y\mid r)=cr+c(1-r)=c$. The exact posterior of $r$ is uniform. Holding $q(L=1)=1/2$ fixed gives

$$ \label{eq:vb-mfa-example}
\begin{split}
h(r)&=\tfrac12\ln(cr)+\tfrac12\ln(c(1-r))\\
&=\ln c+\tfrac12\ln r+\tfrac12\ln(1-r),\\
q^\star(r)&\propto r^{1/2}(1-r)^{1/2}.
\end{split}
$$

This is a [beta density](/D/beta) with both shapes $3/2$. Symmetry makes the expected log odds $\mathrm{E}[\ln r]-\mathrm{E}[\ln(1-r)]$ zero. The two updated label weights are therefore equal, returning $q(L=1)=1/2$. At this fixed point the [beta variance](/P/beta-var) is $(3/2)^2/(3^2\cdot4)=1/16$, whereas the exact uniform posterior has variance $1/12$.
