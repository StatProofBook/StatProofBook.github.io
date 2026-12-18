---
layout: proof
mathjax: true

author: "Pier Nine QA"
date: 2026-12-12 21:15:00

title: "Exact prediction interval for a future Poisson count with known exposure"
chapter: "Statistical Models"
section: "Count data"
topic: "Poisson distribution with exposure values"
theorem: "Exact prediction interval"

sources:
  - authors: "Krishnamoorthy K, Peng J"
    year: 2011
    title: "Improved closed-form prediction intervals for binomial and Poisson distributions"
    in: "Journal of Statistical Planning and Inference"
    pages: "vol. 141, iss. 5, pp. 1709–1718, sec. 3.1, eqs. (14)–(15)"
    url: "https://userweb.ucs.louisiana.edu/~kxk4695/Bin_Pois_PRI.pdf"
    doi: "10.1016/j.jspi.2010.11.021"

proof_id: "P588"
shortcut: "poissexp-pi"
---


**Theorem:** Let $Y_1,\ldots,Y_n$ be past counts and $Z$ a future count, all [independent](/D/ind) with [Poisson distributions with known exposures](/D/poissexp)

$$ \label{eq:poissexp-pi-model}
Y_i \sim \mathrm{Poiss}(\lambda x_i), \quad i=1,\ldots,n,
\qquad Z \sim \mathrm{Poiss}(\lambda t) \; .
$$

Here $n \geq 1$, the common rate $\lambda \geq 0$ is unknown and the fixed exposures $x_1,\ldots,x_n,t$ are positive. Write $S=\sum_{i=1}^n Y_i$, $E=\sum_{i=1}^n x_i$, $p=E/(E+t)$ and $a=\alpha/2$ for $0<\alpha<1$.

For an observed total $S=s$ and each candidate $z \in \mathbb{N}_0$, use a [binomial variable](/D/bin) $B_{s+z} \sim \mathrm{Bin}(s+z,p)$ to compute the two inclusive tails

$$ \label{eq:poissexp-pi-tails}
\begin{split}
\ell_s(z) &= \mathrm{Pr}(B_{s+z} \geq s), \\
u_s(z) &= \mathrm{Pr}(B_{s+z} \leq s) \; .
\end{split}
$$

The set

$$ \label{eq:poissexp-pi-set}
I(s) = \left\lbrace z \in \mathbb{N}_0 \mid \ell_s(z)>a,\ u_s(z)>a \right\rbrace
$$

is a nonempty finite interval of integers. It is an exact prediction interval in the sense that

$$ \label{eq:poissexp-pi-coverage}
\mathrm{Pr}_{\lambda}\!\left(Z \in I(S)\right) \geq 1-\alpha
\qquad \text{for every } \lambda \geq 0 \; .
$$

This probability averages over both the past and the future counts. Discreteness can make the coverage larger than $1-\alpha$. The construction extends the exact limits of Krishnamoorthy and Peng (2011, Section 3.1) from sample sizes to arbitrary positive exposures.


**Proof:** First suppose $\lambda>0$. To combine exposures, take independent Poisson counts $V,W$ with means $\lambda v,\lambda w$. The [Poisson mass function](/P/poiss-pmf) and the binomial theorem give

$$ \label{eq:poissexp-pi-add}
\begin{split}
\mathrm{Pr}_{\lambda}(V+W=m)
&= e^{-\lambda(v+w)} \frac{\lambda^m}{m!}
   \sum_{j=0}^m \binom{m}{j} v^j w^{m-j} \\
&= e^{-\lambda(v+w)} \frac{[\lambda(v+w)]^m}{m!} \; .
\end{split}
$$

Repeated application gives $S \sim \mathrm{Poiss}(\lambda E)$ and $M=S+Z \sim \mathrm{Poiss}(\lambda(E+t))$. Since $S$ and $Z$ are independent, the [conditional probability](/D/prob-cond) for $0 \leq j \leq m$ is

$$ \label{eq:poissexp-pi-condition}
\begin{split}
\mathrm{Pr}_{\lambda}(S=j \mid M=m)
&= \frac{\mathrm{Pr}_{\lambda}(S=j)\,\mathrm{Pr}_{\lambda}(Z=m-j)}
        {\mathrm{Pr}_{\lambda}(M=m)} \\
&= \binom{m}{j}
   \left(\frac{E}{E+t}\right)^j
   \left(\frac{t}{E+t}\right)^{m-j} \; .
\end{split}
$$

This is the [binomial mass function](/P/bin-pmf) with parameters $m,p$. The unknown rate has cancelled. Given $M=s+z$, the event $Z\leq z$ is the event $S\geq s$, and $Z\geq z$ is the event $S\leq s$. Thus \eqref{eq:poissexp-pi-tails} gives the lower and upper conditional tails for $Z$. Each new candidate changes the total used in the calculation.

To see why the accepted candidates form an interval, fix $s$. Construct $B_m$ as the number of successes in the first $m$ independent [Bernoulli trials](/D/bern) with success probability $p$, starting at $B_0=0$. Since $B_m \leq B_{m+1} \leq B_m+1$, the function $\ell_s$ is nondecreasing and $u_s$ is nonincreasing. Also $u_s(0)=1$. By the [binomial distribution function](/P/bin-cdf),

$$ \label{eq:poissexp-pi-limit}
u_s(z) = \sum_{j=0}^{s} \binom{s+z}{j} p^j (1-p)^{s+z-j}
\longrightarrow 0 \qquad (z\to\infty) \; .
$$

Indeed, each of the $s+1$ terms is a polynomial in $z$ times $(1-p)^z$, and $0<1-p<1$. Since $\ell_s(z)\geq 1-u_s(z)$, we have $\ell_s(z)\to 1$.

Let $L$ be the first candidate with $\ell_s(L)>a$. If $L=0$, then $u_s(L)=1$. Otherwise, with $m=s+L$, at most one new success can occur on the last trial. Hence

$$ \label{eq:poissexp-pi-crossing}
u_s(L) = \mathrm{Pr}(B_m\leq s)
\geq \mathrm{Pr}(B_{m-1}\leq s-1)
= 1-\ell_s(L-1) \geq 1-a > a \; .
$$

Thus $L$ passes both tests. Starting at $L$, stop at the first $z$ with $u_s(z)\leq a$ and put $U=z-1$. The limits above guarantee termination, and monotonicity gives $I(s)=\lbrace L,\ldots,U\rbrace$.

In particular, when $s=0$, we have $\ell_0(z)=1$ and $u_0(z)=(1-p)^z$. The strict inequality $(1-p)^z>a$ gives

$$ \label{eq:poissexp-pi-zero}
L=0, \qquad U=\left\lceil \frac{\log a}{\log(1-p)} \right\rceil-1 \; .
$$

For example, take $E=2$, $t=1$ and $\alpha=0.05$. If no events were observed, then $u_0(3)=1/27>0.025$ and $u_0(4)=1/81<0.025$, giving $I(0)=\lbrace 0,1,2,3\rbrace$. The coverage guarantee need not hold conditional on $S=0$. By independence, the chance of $Z\leq 3$ given $S=0$ tends to zero as $\lambda$ increases.

For coverage, fix the actual total $M=m$. Now $Z=m-S$, so both tests use the same $B_m$ for every possible $S$. The values $j \in \lbrace 0,\ldots,m\rbrace$ with $\mathrm{Pr}(B_m\geq j)\leq a$ form an upper tail. If it is nonempty and starts at $k$, its conditional probability by \eqref{eq:poissexp-pi-condition} is $\mathrm{Pr}(B_m\geq k)\leq a$. Likewise, the values with $\mathrm{Pr}(B_m\leq j)\leq a$ form a lower tail. If it ends at $h$, its conditional probability is $\mathrm{Pr}(B_m\leq h)\leq a$. Empty tails have probability zero. Missing the interval requires at least one of these events, so

$$ \label{eq:poissexp-pi-error}
\mathrm{Pr}_{\lambda}\!\left(Z\notin I(S)\mid M=m\right)\leq 2a=\alpha \; .
$$

Averaging over $M$ by the [law of total probability](/P/prob-tot) proves \eqref{eq:poissexp-pi-coverage} for $\lambda>0$. At $\lambda=0$, both $S$ and $Z$ equal zero with probability one. Since $0\in I(0)$ by \eqref{eq:poissexp-pi-zero}, coverage is then one.
