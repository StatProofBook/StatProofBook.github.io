---
layout: proof
mathjax: true

author: "OpenAI Codex for apolmig"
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

proof_id: "P595"
shortcut: "poissexp-corr"
username: "apolmig"
---


**Theorem:** Let $X\sim\mathrm{Poiss}(\mu)$ be a random exposure with $\mu>0$. Suppose that, given $X=x$, the count $Y$ follows a [Poisson distribution with exposure](/D/poissexp),

$$ \label{eq:poissexp-corr-conditional-law}
Y\mid X=x\sim\mathrm{Poiss}(\lambda x),\qquad \lambda>0,
$$

where $Y=0$ almost surely when $x=0$. The [correlation coefficient](/D/corr) of $X$ and $Y$ is

$$ \label{eq:poissexp-corr}
\mathrm{Corr}(X,Y)=\sqrt{\frac{\lambda}{1+\lambda}} .
$$

**Proof:** First allow $X$ to be any nonnegative random exposure with finite mean $m>0$ and finite variance $v>0$. By the [Poisson mean](/P/poiss-mean) and [variance](/P/poiss-var), both the conditional mean and the conditional variance of $Y$ equal $\lambda X$. Write $R=Y-\lambda X$. Since $\mathrm{E}(R\mid X)=0$, [iterated expectation](/P/mean-tot) gives $\mathrm{E}(R)=0$ and $\mathrm{E}(XR)=\mathrm{E}[X\,\mathrm{E}(R\mid X)]=0$. Hence $\mathrm{Cov}(X,R)=0$. The [law of total variance](/P/var-tot) gives $\mathrm{Var}(R)=\mathrm{E}(\lambda X)=\lambda m$.

Using $Y=\lambda X+R$, we obtain

$$ \label{eq:poissexp-corr-moments}
\mathrm{Cov}(X,Y)=\lambda v,\qquad
\mathrm{Var}(Y)=\lambda^2 v+\lambda m .
$$

Dividing the covariance by the product of the standard deviations gives $\mathrm{Corr}(X,Y)=\sqrt{\lambda v/(m+\lambda v)}$. For a Poisson exposure, $m=v=\mu$, which yields \eqref{eq:poissexp-corr}.
