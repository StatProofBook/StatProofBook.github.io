---
layout: proof
mathjax: true

author: "Pier Nine QA"
date: 2026-12-12 21:15:00

title: "Exact confidence interval for the rate of the Poisson distribution with exposure values"
chapter: "Statistical Models"
section: "Count data"
topic: "Poisson distribution with exposure values"
theorem: "Exact confidence interval"

sources:
  - authors: "Garwood, F."
    year: 1936
    title: "Fiducial Limits for the Poisson Distribution"
    in: "Biometrika"
    pages: "vol. 28, iss. 3–4, pp. 437–442"
    doi: "10.1093/biomet/28.3-4.437"

proof_id: "P586"
shortcut: "poissexp-ci"
---


**Theorem:** For an integer $n\geq 1$, let $Y_1,\ldots,Y_n$ be [independent](/D/ind) counts with a common rate $\lambda \geq 0$ and [fixed exposure values](/D/poissexp) $x_i \geq 0$ that may differ across observations. Suppose that

$$ \label{eq:poissexp-ci-model}
Y_i \sim \mathrm{Poiss}(\lambda x_i), \quad i=1,\ldots,n, \qquad
E = \sum_{i=1}^n x_i > 0 \, .
$$

We extend the [Poisson distribution](/D/poiss) to mean zero by assigning probability one to the count zero. Write $T=\sum_{i=1}^n Y_i$ and $t=\sum_{i=1}^n y_i$ for the total count and its observed value. For $0 < \alpha < 1$, put $a=\alpha/2$. Let $Q_\nu(p)$ be the $p$-[quantile](/D/qf) of the [chi-squared distribution](/D/chi2) with $\nu$ degrees of freedom.

The equal-tailed Garwood [confidence interval](/D/ci) for $\lambda$ is $[L(t),U(t)]$ with

$$ \label{eq:poissexp-ci-limits}
\begin{split}
L(t) &= \begin{cases}
0, & t=0, \\
\dfrac{Q_{2t}(a)}{2E}, & t \geq 1,
\end{cases} \\
U(t) &= \frac{Q_{2(t+1)}(1-a)}{2E}, \quad t \geq 0 \, .
\end{split}
$$

For these discrete data, exactness means that the closed interval has at least its nominal coverage for every sample size,

$$ \label{eq:poissexp-ci-coverage}
\mathrm{Pr}_\lambda\bigl(L(T) \leq \lambda \leq U(T)\bigr) \geq 1-\alpha
\quad \text{for every } \lambda \geq 0 \, .
$$


**Proof:** First reduce the data to one Poisson count. A zero exposure contributes zero to $T$ with probability one. Omit these terms and let $n$ denote the number of remaining observations for this calculation. For $\lambda>0$, independence and the [Poisson probability mass function](/P/poiss-pmf) give, for every integer $t\geq 0$,

$$ \label{eq:poissexp-ci-sum}
\begin{split}
\mathrm{Pr}_\lambda(T=t)
&= \sum_{y_1+\cdots+y_n=t}
   \prod_{i=1}^n \frac{e^{-\lambda x_i}(\lambda x_i)^{y_i}}{y_i!} \\
&= \frac{e^{-\lambda E}\lambda^t}{t!}
   \sum_{y_1+\cdots+y_n=t}
   \frac{t!}{y_1!\cdots y_n!}\prod_{i=1}^n x_i^{y_i} \\
&= \frac{e^{-\lambda E}(\lambda E)^t}{t!} \, .
\end{split}
$$

The sums run over nonnegative integer counts. The multinomial theorem identifies the second sum with $(x_1+\cdots+x_n)^t=E^t$. Thus $T$ has Poisson mean $\mu=\lambda E$. This also holds at $\lambda=0$, when every count is zero almost surely.

To find a confidence interval for $\mu$, let $N_u \sim \mathrm{Poiss}(u)$ for a candidate mean $u\geq 0$ and put $H_k(u)=\mathrm{Pr}(N_u\geq k)$. We have $H_0(u)=1$. For any integer $k\geq 1$, the [discrete distribution function](/P/cdf-pmf) gives

$$ \label{eq:poissexp-ci-tail}
H_k(u)=1-e^{-u}\sum_{j=0}^{k-1}\frac{u^j}{j!} \, .
$$

For $u>0$, differentiating the finite sum leaves only its last term,

$$ \label{eq:poissexp-ci-derivative}
\begin{split}
H_k'(u)
&=e^{-u}\left(\sum_{j=0}^{k-1}\frac{u^j}{j!}
       -\sum_{j=1}^{k-1}\frac{u^{j-1}}{(j-1)!}\right) \\
&=e^{-u}\frac{u^{k-1}}{(k-1)!} \, .
\end{split}
$$

The second sum is empty for $k=1$. Let $G_\nu$ denote the [distribution function](/D/cdf) of $\chi^2(\nu)$. [Integrating](/P/cdf-pdf) the [chi-squared density](/P/chi2-pdf) and substituting $z=2v$ gives

$$ \label{eq:poissexp-ci-chi}
\begin{split}
G_{2k}(2u)
&=\int_0^{2u}\frac{z^{k-1}e^{-z/2}}{2^k\Gamma(k)}\,\mathrm{d}z \\
&=\int_0^u \frac{v^{k-1}e^{-v}}{(k-1)!}\,\mathrm{d}v
= H_k(u) \, .
\end{split}
$$

Here $\Gamma(k)=(k-1)!$, and the last equality follows from \eqref{eq:poissexp-ci-derivative} and $H_k(0)=0$. Hence $H_k$ increases continuously and strictly from zero to a limit of one. For $0<p<1$, the unique solution of $H_k(u)=p$ is $u=Q_{2k}(p)/2$.

Retain a candidate mean when both tail probabilities, each including the observed count $t$, are at least $a$. The conditions are

$$ \label{eq:poissexp-ci-invert}
\begin{split}
\mathrm{Pr}(N_u\geq t) &= H_t(u) \geq a, \\
\mathrm{Pr}(N_u\leq t) &= 1-H_{t+1}(u) \geq a \, .
\end{split}
$$

The complement of $N_u\leq t$ starts at $t+1$, which accounts for the two extra degrees of freedom in the upper limit. For $t\geq 1$ the first condition gives $u\geq Q_{2t}(a)/2$. For $t=0$ it holds for every $u\geq 0$. The second condition gives $u\leq Q_{2(t+1)}(1-a)/2$ for all $t$. Dividing by $E>0$ yields \eqref{eq:poissexp-ci-limits}. In particular, when $t=0$, the second condition becomes $e^{-u}\geq a$, so the interval is $[0,-\log(a)/E]$.

To see that the limits are ordered for $t\geq 1$, take $u=E L(t)$. Then $H_{t+1}(u)\leq H_t(u)=a<1-a$. Since $H_{t+1}(E U(t))=1-a$ and $H_{t+1}$ increases strictly, $L(t)<U(t)$.

It remains to check coverage. Fix $\lambda>0$ and the corresponding mean $\mu=\lambda E$. By \eqref{eq:poissexp-ci-invert}, a miss occurs precisely when $H_T(\mu)<a$ or $1-H_{T+1}(\mu)<a$. The inequalities are strict because the endpoints are included.

As the count $t$ increases, $H_t(\mu)$ decreases from one to zero. There is therefore a first integer $r$ with $H_r(\mu)<a$. All counts from $r$ onwards give the first kind of miss, so

$$ \label{eq:poissexp-ci-upper-tail}
\mathrm{Pr}_\lambda\bigl(L(T)>\lambda\bigr)
=\mathrm{Pr}_\lambda(T\geq r)=H_r(\mu)<a \, .
$$

The lower-tail probability $1-H_{t+1}(\mu)$ increases to one. If it is already at least $a$ for $t=0$, the second kind of miss is impossible. Otherwise there is a last integer $s$ for which it is below $a$, and

$$ \label{eq:poissexp-ci-lower-tail}
\mathrm{Pr}_\lambda\bigl(U(T)<\lambda\bigr)
=\mathrm{Pr}_\lambda(T\leq s)=1-H_{s+1}(\mu)<a \, .
$$

By [Boole's inequality](/P/bool-ineq), the probability of either miss is at most $2a=\alpha$. Discreteness can make the actual tail probabilities smaller than their common allowance $a$. Finally, if $\lambda=0$, then $T=0$ almost surely and $L(0)=0$, so coverage is one. This proves \eqref{eq:poissexp-ci-coverage}.
