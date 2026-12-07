---
layout: proof
mathjax: true

author: "Tendermain (AI-generated contribution by Codex)"
date: 2026-12-06 15:30:00

title: "Chi-squared distribution maximizes differential entropy for fixed mean and logarithmic expectation"
chapter: "Probability Distributions"
section: "Univariate continuous distributions"
topic: "Chi-squared distribution"
theorem: "Maximum entropy distribution"
sources:
  - authors: "Jonathan Borwein, Phil Howlett and Julia Piantadosi"
    year: 2014
    title: "Modelling and Simulation of Seasonal Rainfall Using the Principle of Maximum Entropy"
    in: "Entropy"
    pages: "16(2), 747-769, section 4"
    doi: "10.3390/e16020747"
    url: "https://www.mdpi.com/1099-4300/16/2/747"
  - authors: "Wikipedia contributors"
    year: 2026
    title: "Chi-squared distribution"
    in: "Wikipedia, retrieved on 2026-12-06"
    pages: "Section on entropy"
    url: "https://en.wikipedia.org/wiki/Chi-squared_distribution#Entropy"
  - authors: "Joram Soch"
    year: 2020
    title: "Logarithmic expectation of the gamma distribution"
    in: "The Book of Statistical Proofs"
    url: "https://statproofbook.github.io/P/gam-logmean"

proof_id: "P613"
shortcut: "chi2-maxent"
username: "tendermainai-max"
---


**Theorem:** Let $k>0$, set $a=k/2$, and write $\psi=\Gamma'/\Gamma$. For real degrees of freedom we use the gamma extension of the chi-squared law. Among probability densities $f$ on $(0,\infty)$ satisfying

$$ \label{eq:chi2-constraints}
\mathrm{E}_f[X]=k, \qquad \mathrm{E}_f[\ln X]=\psi(a)+\ln 2 ,
$$

the [chi-squared distribution](/D/chi2) with $k$ degrees of freedom uniquely maximizes differential entropy, up to equality of densities almost everywhere. In natural units, the sharp bound is

$$ \label{eq:chi2-maxent}
h(f) \le a+\ln[2\Gamma(a)]+(1-a)\psi(a) .
$$


**Proof:** The [chi-squared density](/P/chi2-gam) is $q(x)=x^{a-1}e^{-x/2}/[2^a\Gamma(a)]$ for $x>0$. As a gamma density with shape $a$ and rate $1/2$, it has [mean](/P/gam-mean) $2a$ and [logarithmic expectation](/P/gam-logmean) $\psi(a)+\ln 2$. Thus $q$ satisfies both constraints.

Since $\ln q(x)$ is affine in $x$ and $\ln x$, its expectation is the same under every admissible $f$. Using $\eqref{eq:chi2-constraints}$ gives

$$ \label{eq:chi2-crossent}
-\mathrm{E}_f[\ln q(X)]
= a\ln 2+\ln\Gamma(a)-(a-1)(\psi(a)+\ln 2)+a
= h(q).
$$

Both prescribed expectations are finite, so $\ln q$ is absolutely integrable under $f$. Put $t=f/q$ and take $0\ln 0=0$. Since $t\ln t-t+1\ge 0$ for $t\ge 0$, with equality only at $t=1$, we obtain

$$ \label{eq:chi2-gap}
h(q)-h(f)
=\int_0^\infty q(x)\,[t(x)\ln t(x)-t(x)+1]\,\mathrm{d}x
\ge 0 .
$$

Indeed, $\int q(t-1)=0$ and $t\ln t\ge -1/e$, so the identity also holds when $h(f)=-\infty$. Since $q>0$ throughout $(0,\infty)$, equality requires and suffices that $f=q$ almost everywhere. Simplifying $\eqref{eq:chi2-crossent}$ proves $\eqref{eq:chi2-maxent}$.
