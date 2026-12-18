---
layout: proof
mathjax: true

author: "Pier Nine QA"
date: 2026-12-12 21:15:00

title: "Minimum-variance unbiased estimation of a zero-count probability from Poisson data with exposures"
chapter: "Statistical Models"
section: "Count data"
topic: "Poisson distribution with exposure values"
theorem: "Minimum-variance unbiased estimation of a zero-count probability"

sources:
  - authors: "DasGupta, Anirban"
    year: "n.d."
    title: "Classic Theory of Point Estimation"
    pages: "Example 6.31, equal unit exposures"
    url: "https://www.stat.purdue.edu/~dasgupta/528-5.pdf#page=34"
  - authors: "Blackwell, David"
    year: 1947
    title: "Conditional Expectation and Unbiased Sequential Estimation"
    in: "The Annals of Mathematical Statistics"
    pages: "vol. 18, no. 1, pp. 105–110"
    doi: "10.1214/aoms/1177730497"

proof_id: "P589"
shortcut: "poissexp-zero"
---


**Theorem:** Let $Y_1,\ldots,Y_n$ be [independent](/D/ind) [Poisson counts with fixed exposures](/D/poissexp) $x_i>0$ and common rate $\lambda>0$. Write

$$ \label{eq:poissexp-zero-model}
Y_i\sim\mathrm{Poiss}(\lambda x_i), \qquad
X=\sum_{i=1}^n x_i, \qquad S=\sum_{i=1}^n Y_i \; .
$$

For a fixed future exposure $t>0$, the probability of observing zero events at the same rate is $q(\lambda)=\exp(-\lambda t)$. Among all [unbiased estimators](/D/est-bias) of $q(\lambda)$ based on these counts with finite variance at every rate, the unique estimator of minimum variance at every rate is

$$ \label{eq:poissexp-zero-est}
\widehat q=\left(1-\frac{t}{X}\right)^S,
\qquad 0^0=1 \; .
$$

An unbiased estimator taking values in $[0,1]$ exists if and only if $t\leq X$.


**Proof:** The [Poisson mass function](/P/poiss-pmf) at zero with mean $\lambda t$ gives $q(\lambda)$. First find the distribution of $S$. For any integer $s\geq 0$, sum the joint mass over nonnegative counts with total $s$. Independence gives

$$ \label{eq:poissexp-zero-total}
\begin{split}
\mathrm{Pr}_\lambda(S=s)
&=e^{-\lambda X}\lambda^s
  \sum_{y_1+\cdots+y_n=s}\prod_{i=1}^n\frac{x_i^{y_i}}{y_i!}\\
&=e^{-\lambda X}\frac{(\lambda X)^s}{s!}\; .
\end{split}
$$

The last step follows by expanding $(x_1+\cdots+x_n)^s$. Each product $\prod_i x_i^{y_i}$ occurs $s!/\prod_i y_i!$ times. For any real number $a$, the exponential series now gives

$$ \label{eq:poissexp-zero-pgf}
\mathrm{E}_\lambda[a^S]
=e^{-\lambda X}\sum_{s=0}^{\infty}\frac{(a\lambda X)^s}{s!}
=e^{\lambda X(a-1)}\; .
$$

The series converges absolutely even when $a$ is negative. With $a=1-t/X$ its sum is $e^{-\lambda t}$. With $a=(1-t/X)^2$ its sum is finite, so $\widehat q$ is unbiased and has finite second moment.

Now take any competitor $U=U(Y_1,\ldots,Y_n)$. To see what information is lost by retaining only $S$, divide the joint mass of an allocation $y$ with total $s$ by \eqref{eq:poissexp-zero-total}. Its [conditional probability](/D/prob-cond) is

$$ \label{eq:poissexp-zero-allocation}
\mathrm{Pr}_\lambda(Y_1=y_1,\ldots,Y_n=y_n\mid S=s)
=\frac{s!}{\prod_{i=1}^n y_i!}
 \prod_{i=1}^n\left(\frac{x_i}{X}\right)^{y_i}\; .
$$

The rate cancels. Thus $g(s)=\mathrm{E}_\lambda[U\mid S=s]$ is a fixed weighted average of the values $U(y)$ that does not depend on $\lambda$. By [total expectation](/P/mean-tot), $\mathrm{E}_\lambda[g(S)]=q(\lambda)$. Substituting \eqref{eq:poissexp-zero-total} and multiplying by $e^{\lambda X}$ gives, with $z=\lambda X$,

$$ \label{eq:poissexp-zero-unique}
\sum_{s=0}^{\infty}g(s)\frac{z^s}{s!}
=e^{(1-t/X)z}
=\sum_{s=0}^{\infty}\left(1-\frac{t}{X}\right)^s\frac{z^s}{s!}
\qquad (z>0)\; .
$$

Both power series converge absolutely at every positive $z$. For the left side, the absolute sum is bounded by $e^z\mathrm{E}_{z/X}[|U|]$, which is finite by the second moment assumption. The coefficients must agree. Indeed, if the first difference occurred at index $k$, dividing the difference of the series by $z^k$ and letting $z$ decrease to zero would give a nonzero constant on one side and zero on the other. Hence $g(S)=\widehat q$.

By the [law of total variance](/P/var-tot),

$$ \label{eq:poissexp-zero-optimal}
\mathrm{Var}_\lambda(U)
=\mathrm{Var}_\lambda(\widehat q)
 +\mathrm{E}_\lambda[\mathrm{Var}_\lambda(U\mid S)]
\geq\mathrm{Var}_\lambda(\widehat q)\; .
$$

Equality requires the conditional variance to vanish at every total, since each total has positive probability. Every allocation at a given total has positive weight in \eqref{eq:poissexp-zero-allocation}. Thus equality forces $U(y)=g(s)$ at every allocation, proving uniqueness.

Finally, if $0<t\leq X$, the base in \eqref{eq:poissexp-zero-est} lies in $[0,1)$. At $t=X$ the estimator equals one exactly when $S=0$. If $t>X$, the coefficient argument forces $g(1)=1-t/X<0$. A conditional average of values in $[0,1]$ cannot be negative. Thus no unbiased estimator confined to that interval exists in the latter case.
