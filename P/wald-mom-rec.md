---
layout: proof
mathjax: true

author: "Anonymous"
date: 2026-12-15 06:56:00

title: "Recurrence for real-order moments of the Wald distribution"
chapter: "Probability Distributions"
section: "Univariate continuous distributions"
topic: "Wald distribution"
theorem: "Recurrence for real-order moments"

sources:
  - authors: "Weisstein, E. W."
    year: "n.d."
    title: "Inverse Gaussian Distribution"
    in: "MathWorld, Wolfram Research"
    pages: "eq. (7) for integer orders, accessed 2026-12-15"
    url: "https://mathworld.wolfram.com/InverseGaussianDistribution.html"

proof_id: "P589"
shortcut: "wald-mom-rec"
---


**Theorem:** Let $X$ have a [Wald distribution](/D/wald) with drift rate $\gamma > 0$ and threshold $\alpha > 0$. For every $r \in \mathbb{R}$, the [expectation](/D/mean) $m_r = \mathrm{E}(X^r)$ is finite and satisfies

$$ \label{eq:wald-mom-rec}
\gamma^2 m_{r+1} = (2r-1)m_r + \alpha^2 m_{r-1} \; .
$$

In particular, $m_0 = 1$ and [the mean](/P/wald-mean) $m_1 = \alpha/\gamma$ determine all integer moments, including those of negative order.


**Proof:** For $x > 0$, write the [density](/P/wald-pdf) as

$$ \label{eq:wald-mom-density}
f(x) = \frac{\alpha\,e^{\alpha\gamma}}{\sqrt{2\pi}} x^{-3/2}
       \exp\left(-\frac{\alpha^2}{2x}-\frac{\gamma^2 x}{2}\right) \; .
$$

For any real $s$, the factor $\exp(-\alpha^2/(2x))$ dominates every power of $1/x$ as $x \downarrow 0$. Likewise, $\exp(-\gamma^2 x/2)$ dominates every power of $x$ as $x \to \infty$. Thus $x^s f(x)$ tends to zero at both endpoints. It is bounded near zero and is $O(x^{-2})$ at infinity, so $m_s$ is finite.

Fix $r \in \mathbb{R}$. Differentiation gives

$$ \label{eq:wald-mom-derivative}
2\frac{\mathrm{d}}{\mathrm{d}x}\left[x^{r+1} f(x)\right]
= \left[(2r-1)x^r + \alpha^2 x^{r-1} - \gamma^2 x^{r+1}\right] f(x) \; .
$$

Integrate over $[\varepsilon,R]$ with $0 < \varepsilon < R$. As $\varepsilon \downarrow 0$ and $R \to \infty$, the boundary term $2[R^{r+1}f(R)-\varepsilon^{r+1}f(\varepsilon)]$ tends to zero. Each term on the right is integrable by the preceding bounds, so

$$ \label{eq:wald-mom-zero}
0 = (2r-1)m_r + \alpha^2 m_{r-1} - \gamma^2 m_{r+1} \; .
$$

Rearranging yields \eqref{eq:wald-mom-rec}. Since $\alpha$ and $\gamma$ are positive, one can solve for either outer moment. For example, taking $r = 0$ gives

$$ \label{eq:wald-mom-inverse}
m_{-1} = \frac{\gamma^2 m_1 + m_0}{\alpha^2}
        = \frac{\gamma}{\alpha} + \frac{1}{\alpha^2} \; .
$$

<!-- OpenAI ChatGPT assisted with the derivation, drafting and numerical checks. -->
