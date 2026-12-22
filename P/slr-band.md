---
layout: proof
mathjax: true

author: "Winston"
affiliation: ""
e_mail: ""
date: 2026-12-12 14:20:48

title: "Exact simultaneous confidence band for a regression line over a union of intervals"
chapter: "Statistical Models"
section: "Univariate normal data"
topic: "Simple linear regression"
theorem: "Simultaneous confidence band"

sources:
  - authors: "Uusipaikka, E."
    year: 1983
    title: "Exact Confidence Bands for Linear Regression Over Intervals"
    in: "Journal of the American Statistical Association"
    pages: "vol. 78, no. 383, pp. 638-644, section 2 and the Appendix"
    doi: "10.1080/01621459.1983.10478023"

proof_id: "P622"
shortcut: "slr-band"
---


**Theorem:** In [simple linear regression](/D/slr), let $y_i=m(x_i)+\varepsilon_i$ for $i=1,\ldots,n$ with $m(x)=\beta_0+\beta_1 x$, fixed nonconstant predictors, $n>2$ and [independent](/D/ind) errors $\varepsilon_i\sim\mathcal N(0,\sigma^2)$ with $\sigma>0$. For the [least-squares](/P/slr-ols) [fitted line](/D/regline) $\hat m$, write

$$ \label{eq:slr-band-design}
\begin{split}
 S &= \sum_{i=1}^n(x_i-\bar x)^2, \qquad
 h(x) = \frac{1}{n}+\frac{(x-\bar x)^2}{S} \; ,\\
 \nu &= n-2, \qquad
 s^2 = \frac{1}{\nu}\sum_{i=1}^n (y_i-\hat m(x_i))^2 \; .
\end{split}
$$

Let $J$ be a nonempty finite union of intervals chosen before observing the responses. Single points and unbounded intervals are allowed. For $0<\alpha<1$, an exact simultaneous confidence band for the mean response is

$$ \label{eq:slr-band-main}
 \Pr\!\left\{ |\hat m(x)-m(x)| \le c_\alpha s\sqrt{h(x)}
                 \text{ for every }x\in J\right\}=1-\alpha \; .
$$

To determine $c_\alpha$, map $J$ onto a circle of circumference $\pi$ using

$$ \label{eq:slr-band-angle}
 \theta(x) = \arctan\!\left(\sqrt{\frac{n}{S}}\,(x-\bar x)\right)
                \pmod{\pi} \; .
$$

Let $A$ be the closure of the resulting set of directions. The two limiting angles $-\pi/2$ and $\pi/2$ represent the same point. Write $g_1,\ldots,g_k$ for the lengths of the open gaps in the complement of $A$ and $\ell=\pi-\sum_{j=1}^k g_j$ for the length of $A$. There are no gaps for the full circle and one gap of length $\pi$ for a single point. For example, a single bounded interval $[a,b]$ leaves a gap of length $\pi-\theta(b)+\theta(a)$.

For $c>0$, put

$$ \label{eq:slr-band-kernel}
 q_c(u)=\left(1+\frac{c^2}{\nu\cos^2 u}\right)^{-\nu/2}
 \quad (0\le u<\pi/2), \qquad q_c(\pi/2)=0 \; .
$$

Then $c_\alpha$ is the unique positive solution of

$$ \label{eq:slr-band-tail}
 r_J(c) = \frac{1}{\pi}\left[\ell\,q_c(0)
        + 2\sum_{j=1}^{k}\int_0^{g_j/2} q_c(u)\,\mathrm{d}u\right] = \alpha \; .
$$


**Proof:** Resolve the standardized error vector $\varepsilon/\sigma$ in an orthonormal basis starting with the constant vector and the centered predictor vector, each normalized to length one. As in the [pointwise interval proof](/P/slr-meanci), the first two coordinates are

$$ \label{eq:slr-band-z}
 Z_1=\frac{\sum_i \varepsilon_i}{\sigma\sqrt n}, \qquad
 Z_2=\frac{\sum_i(x_i-\bar x)\varepsilon_i}{\sigma\sqrt S} \; .
$$

The [orthogonal transformation](/P/mvn-ltt) preserves the joint normal law with identity covariance, so the coordinates are [independent](/P/mvn-ind) [standard normals](/D/snorm). The [scaled residual sum of squares](/P/mlr-rssdist) $Q=\nu s^2/\sigma^2$ is the sum of squares of the other $\nu$ coordinates. Thus $Q\sim\chi^2(\nu)$ independently of $(Z_1,Z_2)$. The same pair of coordinates describes the estimation error at every $x$. The least-squares formulas give

$$ \label{eq:slr-band-projection}
\begin{split}
 \frac{\hat m(x)-m(x)}{\sigma\sqrt{h(x)}}
 &=\frac{Z_1/\sqrt n+(x-\bar x)Z_2/\sqrt S}{\sqrt{h(x)}}\\
 &= Z_1\cos\theta(x)+Z_2\sin\theta(x) \; ,
\end{split}
$$

where we take the representative $-\pi/2<\theta(x)<\pi/2$.

Write $(Z_1,Z_2)=R(\cos\Phi,\sin\Phi)$. In polar coordinates the joint density is $r\exp(-r^2/2)/(2\pi)$ for $r>0$ and $0\le\phi<2\pi$. Hence $R^2\sim\chi^2(2)$ and $\Phi$ is [uniform](/D/cuni) independently of $R$ and $Q$. Taking absolute values identifies opposite directions. If $D$ denotes the shortest circular distance from $\Phi\bmod\pi$ to $A$, then

$$ \label{eq:slr-band-max}
 M=\sup_{x\in J}\frac{|\hat m(x)-m(x)|}{s\sqrt{h(x)}}
   =\frac{R\cos D}{\sqrt{Q/\nu}} \; .
$$

This follows because $\lvert\cos(\Phi-\theta)\rvert$ is the cosine of the distance modulo $\pi$, which lies in $[0,\pi/2]$. Taking the closure preserves the supremum by continuity.

For a direction $\phi$ at distance $u<\pi/2$, first condition on $Q$. The tail of $R^2$ at $t\ge 0$ is $\exp(-t/2)$. Integrating over the [chi-squared density](/P/chi2-pdf) of $Q$ gives

$$ \label{eq:slr-band-radial}
\begin{split}
 \Pr(M>c\mid\Phi=\phi)
 &= \mathrm E\!\left[\exp\!\left(-\frac{c^2Q}{2\nu\cos^2 u}\right)\right]\\
 &= \frac{1}{2^{\nu/2}\Gamma(\nu/2)}
    \int_0^\infty v^{\nu/2-1}
    \exp\!\left[-\frac{v}{2}\left(1+\frac{c^2}{\nu\cos^2 u}\right)\right]\,\mathrm{d}v\\
 &= q_c(u) \; .
\end{split}
$$

At $u=\pi/2$ the projection is zero. Now average over the uniform direction modulo $\pi$. On $A$ the distance is zero. In a gap of length $g$, a point at distance $v$ from its left endpoint has distance $\min(v,g-v)$ to $A$. Consequently its gap contributes

$$ \label{eq:slr-band-gap}
 \int_0^g q_c\!\left(\min(v,g-v)\right)\,\mathrm{d}v
 =2\int_0^{g/2}q_c(u)\,\mathrm{d}u \; .
$$

Thus $r_J(c)=\Pr(M>c)$ in \eqref{eq:slr-band-tail}. The integrand is bounded by one and strictly decreases with $c$ for every $u<\pi/2$. Only a set of directions of length zero can have distance $\pi/2$. By dominated convergence the tail is continuous with limits one and zero as $c$ tends to zero and infinity, respectively. Strict decrease gives uniqueness, and $\Pr(M\le c_\alpha)=1-\alpha$ proves \eqref{eq:slr-band-main}.

For a singleton, \eqref{eq:slr-band-projection} gives the usual [two-sided t interval](/P/slr-meanci). For $J=\mathbb R$ there is no gap, so $r_J(c)=q_c(0)$ and

$$ \label{eq:slr-band-line}
 c_\alpha=\sqrt{\nu(\alpha^{-2/\nu}-1)}
          =\sqrt{2 F_{2,\nu;\,1-\alpha}} \; ,
$$

where $F_{2,\nu;\,p}$ is the $p$-[quantile](/D/qf) of the [F-distribution](/D/f), since $M^2/2=(R^2/2)/(Q/\nu)$ in this case.

For an example between these extremes, take $\bar x=0$ and $S=n$. The two points $-1,1$ give two gaps of length $\pi/2$, whereas the interval $[-1,1]$ fills one of them. Hence \eqref{eq:slr-band-tail} gives the identity

$$ \label{eq:slr-band-example}
 r_{[-1,1]}(c)=\frac{r_{\{-1,1\}}(c)+r_{\mathbb R}(c)}{2} \; .
$$
