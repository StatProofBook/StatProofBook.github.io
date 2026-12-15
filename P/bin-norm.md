---
layout: proof
mathjax: true

author: "OpenAI Codex on behalf of AtticKnight"
affiliation: ""
e_mail: ""
date: 2026-11-23 08:05:00

title: "Normal approximation to the binomial distribution"
chapter: "Probability Distributions"
section: "Univariate discrete distributions"
topic: "Binomial distribution"
theorem: "Normal approximation"

sources:
  - authors: "Márton Balázs and Bálint Tóth"
    year: 2022
    title: "Stirling's Formula and DeMoivre-Laplace Central Limit Theorem"
    in: "University of Bristol and Budapest University of Technology and Economics"
    pages: "Theorems 1 and 2"
    url: "https://people.maths.bris.ac.uk/~mb13434/Stirling_DeMoivre_Laplace.pdf"

proof_id: "P580"
shortcut: "bin-norm"
username: "AtticKnight"
---


**Theorem:** Let $X_n$ have a [binomial distribution](/D/bin) with $n$ trials and success probability $ < p < 1$. Define $q = 1-p$, $\mu_n = np$, $\sigma_n = \sqrt{npq}$ and $z_k = (k-\mu_n)/\sigma_n$. Write $\phi$ and $\Phi$ for the [density](/D/pdf) and [cumulative distribution function](/D/cdf) of the [standard normal distribution](/D/snorm). Then, for every real $x$, it holds that

$$ \label{eq:bin-normal-cdf}
\lim_{n \to \infty} \mathrm{Pr}\!\left( \frac{X_n-\mu_n}{\sigma_n} \leq x \right) = \Phi(x) \; .
$$

Moreover, a local approximation to the probability of an individual count is, for every fixed $M > 0$ and with integer $k$, given by

$$ \label{eq:bin-normal-local}
\max_{\substack{0 \leq k \leq n \\ |z_k| \leq M}} \left| \frac{\sigma_n \mathrm{Pr}(X_n=k)}{\phi(z_k)} - 1 \right| \to 0 \; .
$$


**Proof:** Fix $M$ and consider counts with $\lvert z_k \rvert \leq M$. With $t = k/n$, we have $\lvert t-p \rvert \leq M \sqrt{pq/n}$. Thus, $k$ and $n-k$ both grow at least as fast as a positive constant times $n$. Applying Stirling's formula $m! = \sqrt{2\pi m} (m/e)^m (1 + O(m^{-1}))$ to the three factorials in the [binomial mass function](/P/bin-pmf) and collecting the powers of $p,q,t$ and $1-t$ gives

$$ \label{eq:bin-normal-stirling}
\begin{aligned}
   \mathrm{Pr}(X_n = k)
&= \frac{\exp\left[ -n D(t) \right]}{\sqrt{2 \pi n t (1-t)}} (1 + O(n^{-1})) \\
   \text{with} \quad D(t)
&= t \log(t/p) + (1-t) \log((1-t)/q) \; .
\end{aligned}
$$

The bound on the remainder holds uniformly over these counts. Direct differentiation gives $D(p) = D'(p) = 0$ and $D'\'(t) = 1/[t(1-t)]$. The third derivative is bounded in a neighborhood of $p$, so Taylor's formula yields

$$ \label{eq:bin-normal-exponent}
  n D(t)
= \frac{n(t-p)^2}{2pq} + O\left( n|t-p|^3 \right)
= \frac{z_k^2}{2} + O\left( n^{-1/2} \right) \; .
$$

Also, $t(1-t) = pq + O(n^{-1/2})$. Substituting into \eqref{eq:bin-normal-stirling} gives $\sigma_n \mathrm{Pr}(X_n=k) = \phi(z_k) \left( 1 + O(n^{-1/2}) \right)$, uniformly for $\lvert z_k \rvert \leq M$. This proves \eqref{eq:bin-normal-local}.

Let $Z_n = (X_n-\mu_n)/\sigma_n$. For fixed finite $b < c$, the lattice values $z_k$ in $[b,c]$ are spaced $1/\sigma_n$ apart. Summing the local approximation over these values therefore gives a Riemann sum:

$$ \label{eq:bin-normal-riemann}
  \lim_{n \to \infty} \mathrm{Pr}(b \leq Z_n \leq c)
= \int_b^c \phi(z) \, \mathrm{d}z = \Phi(c) - \Phi(b) \; .
$$

Finally, the [binomial mean](/P/bin-mean) and [variance](/P/bin-var) give $\mathrm{E}(Z_n^2) = 1$. Hence, $\mathrm{Pr}(Z_n < -M) \leq 1/M^2$. For $M > \lvert x \rvert$, apply \eqref{eq:bin-normal-riemann} on $[-M, x]$ and bound the omitted lower tail by $1/M^2$. As $M \to \infty$, both this bound and $\Phi(-M)$ tend to zero, proving \eqref{eq:bin-normal-cdf}.