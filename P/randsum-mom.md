---
layout: proof
mathjax: true

author: "fangluyang7-debug"
affiliation: ""
e_mail: ""
date: 2026-12-23 18:08:53

title: "Mean and variance of a random sum with an independent count"
chapter: "General Theorems"
section: "Probability theory"
topic: "Expected value"
theorem: "Mean and variance of a random sum with an independent count"

sources:
  - authors: "I. Goldsheid"
    year: "n.d."
    title: "Random Sums"
    in: "Probability Models, Queen Mary University of London"
    url: "https://webspace.maths.qmul.ac.uk/i.goldsheid/MTH5121/PMNotes3.pdf"

proof_id: "P598"
shortcut: "randsum-mom"
username: "fangluyang7-debug"
---


**Theorem:** Let $N$ be a nonnegative integer-valued random variable with $\mathrm E N^2<\infty$. Let $X_1,X_2,\ldots$ be independent and identically distributed, independent of $N$, with mean $\mu$, variance $\sigma^2$, and finite second moment. Define $S=\sum_{i=1}^N X_i$, with the empty sum equal to zero. Then

$$ \label{eq:randsum-mom-1}
\mathrm E S=\mu\,\mathrm E N,\qquad
\mathrm{Var}(S)=\sigma^2\mathrm E N+\mu^2\mathrm{Var}(N).
$$

**Proof:** For each $n$ with $\Pr(N=n)>0$, independence and the [variance formula for a sum](/P/var-sum) give

$$ \label{eq:randsum-mom-2}
\mathrm E(S\mid N=n)=n\mu,\qquad
\mathrm{Var}(S\mid N=n)=n\sigma^2.
$$

Adding the squared conditional mean to the conditional variance gives

$$ \label{eq:randsum-second}
\mathrm E(S^2\mid N=n)=n\sigma^2+n^2\mu^2.
$$

These identities include $n=0$. Since $S^2$ is nonnegative, summing the conditional second moment over the count distribution is valid and gives

$$ \label{eq:randsum-mom-3}
\mathrm E S^2=\sigma^2\mathrm E N+\mu^2\mathrm E N^2<\infty.
$$

Thus $S$ is integrable. Applying the [law of total expectation](/P/mean-tot) to the first identity yields the asserted mean. Subtracting $(\mathrm E S)^2$ from the second moment yields the variance. In particular, the contribution $\mu^2\mathrm{Var}(N)$ vanishes when the summands have mean zero.
