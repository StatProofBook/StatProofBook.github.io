---
layout: proof
mathjax: true

author: "apolmig"
affiliation: ""
e_mail: ""
date: 2026-11-30 05:42:00

title: "Correlation between a Poisson count and its Poisson exposure"
chapter: "Statistical Models"
section: "Count data"
topic: "Poisson distribution with exposure values"
theorem: "Correlation with a Poisson exposure"

sources:
  - authors: "Probability and Statistics (@probnstat)"
    year: 2023
    title: "A problem on finding correlation coefficient for Poisson random variables"
    in: "X"
    pages: "problem posted on 2023-10-10"
    url: "https://x.com/probnstat/status/1711765207411015966"

proof_id: "P605"
shortcut: "poissexp-corr"
username: "apolmig"
---


**Theorem:** Consider one observation from the [Poisson model with exposure values](/D/poissexp). Write $X_i$ and $Y_i$ for the random exposure and count whose observed values are $x_i$ and $y_i$. Suppose

$$ \label{eq:poissexp-corr-law}
X_i\sim\mathrm{Poiss}(\mu),\qquad
Y_i\mid X_i=x_i\sim\mathrm{Poiss}(\lambda x_i),\qquad \mu,\lambda>0.
$$

At zero exposure the count is zero almost surely. The unconditional [correlation](/D/corr) is

$$ \label{eq:poissexp-corr}
\mathrm{Corr}(X_i,Y_i)=\sqrt{\frac{\lambda}{1+\lambda}} .
$$


**Proof:** First let $X_i$ be any nonnegative random exposure with finite mean $m>0$ and finite variance $v>0$. By the [Poisson mean](/P/poiss-mean) and [variance](/P/poiss-var), both conditional moments $\mathrm{E}(Y_i\mid X_i)$ and $\mathrm{Var}(Y_i\mid X_i)$ equal $\lambda X_i$. Define $R_i=Y_i-\lambda X_i$. Then

$$ \label{eq:poissexp-center}
\begin{split}
\mathrm{E}(R_i\mid X_i)&=\lambda X_i-\lambda X_i=0,\\
\mathrm{E}(R_i)&=\mathrm{E}[\mathrm{E}(R_i\mid X_i)]=0,\\
\mathrm{E}(Y_i)&=\lambda m,\qquad
Y_i-\mathrm{E}(Y_i)=\lambda(X_i-m)+R_i .
\end{split}
$$

By [iterated expectation](/P/mean-tot), the cross term vanishes and the remainder has second moment $\lambda m$,

$$ \label{eq:poissexp-residual}
\begin{split}
\mathrm{E}[(X_i-m)R_i]
&=\mathrm{E}[(X_i-m)\mathrm{E}(R_i\mid X_i)]=0,\\
\mathrm{E}(R_i^2)&=\mathrm{E}[\mathrm{E}(R_i^2\mid X_i)]
=\mathrm{E}[\mathrm{Var}(Y_i\mid X_i)]=\lambda m .
\end{split}
$$

Expanding the centered product and square gives

$$ \label{eq:poissexp-corr-moments}
\begin{split}
\mathrm{Cov}(X_i,Y_i)&=\mathrm{E}[(X_i-m)(\lambda(X_i-m)+R_i)]\\
&=\lambda\mathrm{E}[(X_i-m)^2]+\mathrm{E}[(X_i-m)R_i]=\lambda v,\\
\mathrm{Var}(Y_i)&=\mathrm{E}[(\lambda(X_i-m)+R_i)^2]\\
&=\lambda^2 v+2\lambda\mathrm{E}[(X_i-m)R_i]+\mathrm{E}(R_i^2)\\
&=\lambda^2 v+\lambda m .
\end{split}
$$

For a Poisson exposure $m=v=\mu$. Substitution gives

$$ \label{eq:poissexp-corr-result}
\begin{split}
\mathrm{Corr}(X_i,Y_i)
&=\frac{\lambda v}{\sqrt{v(\lambda^2v+\lambda m)}}\\
&=\frac{\lambda\mu}{\sqrt{\mu(\lambda^2\mu+\lambda\mu)}}\\
&=\frac{\lambda\mu}{\mu\sqrt{\lambda(1+\lambda)}}
=\sqrt{\frac{\lambda}{1+\lambda}} .
\end{split}
$$
