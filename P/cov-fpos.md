---
layout: proof
mathjax: true

author: "Haifeng Cheng (AI-assisted)"
affiliation: ""
e_mail: ""
date: 2026-12-20 14:19:00

title: "Covariance of finite-population order statistics"
chapter: "General Theorems"
section: "Probability theory"
topic: "Covariance"
theorem: "Finite-population order statistics"

sources:
  - authors: "B. O’Neill"
    year: 2025
    title: "The Distribution of Order Statistics Under Sampling Without Replacement"
    in: "Journal of Statistical Theory and Applications"
    pages: "vol. 24, pp. 663–698, Theorem 2 (univariate moments)"
    doi: "10.1007/s44199-025-00125-y"

proof_id: "P0"
shortcut: "cov-fpos"
username: "HaifengCheng-chengdu"
---


**Theorem:** Draw a [simple random sample without replacement](/D/samp-srs) of size $n$ from $\lbrace 1,\ldots,N\rbrace$, where $1\leq n\leq N$. Write the sampled labels in increasing order as $X_{(1)}<\cdots<X_{(n)}$. For $1\leq r\leq s\leq n$, their [covariance](/D/cov) is

$$ \label{eq:fc-result}
\mathrm{Cov}\left(X_{(r)},X_{(s)}\right)
= \frac{r(n+1-s)(N+1)(N-n)}{(n+1)^2(n+2)} \, .
$$


**Proof:** Write $X=X_{(r)}$ and $Y=X_{(s)}$. First suppose $r<s$. The possible values of $Y$ are $s\leq y\leq N-n+s$, since $s-1$ smaller labels and $n-s$ larger labels must be available. Given $Y=y$, any particular set of $s-1$ sampled labels below $y$ can be completed in exactly $\binom{N-y}{n-s}$ ways by choosing the labels above $y$. Thus the lower labels form a uniform sample of size $s-1$ from $\lbrace 1,\ldots,y-1\rbrace$. Applying the [mean formula for a finite-population order statistic](/P/mean-fpos) to this smaller sample gives

$$ \label{eq:fc-cond}
\mathrm{E}(X\mid Y=y)
=\frac{r((y-1)+1)}{(s-1)+1}=\frac{r}{s}y \, .
$$

For $r=s$ the same identity holds because $X=Y$. Set $\mu=\mathrm{E}(Y)=s(N+1)/(n+1)$. By the [law of total expectation](/P/mean-tot), $\mathrm{E}(X)=(r/s)\mu$. Apply the same law to the centered product. Since $Y-\mu$ is fixed conditional on $Y$, it can be taken outside the inner expectation. Hence

$$ \label{eq:fc-reduce}
\begin{split}
\mathrm{Cov}(X,Y)
&=\mathrm{E}\left[\mathrm{E}\left((X-\mathrm{E}(X))(Y-\mu)\mid Y\right)\right]\\
&=\mathrm{E}\left[(Y-\mu)\left(\mathrm{E}(X\mid Y)-\mathrm{E}(X)\right)\right]\\
&=\frac{r}{s}\,\mathrm{E}\left[(Y-\mu)^2\right]
=\frac{r}{s}\,\mathrm{Var}(Y) \, .
\end{split}
$$

It remains to compute the [variance](/D/var) of $Y$. There are $\binom{y-1}{s-1}\binom{N-y}{n-s}$ samples with $Y=y$. The factor $y(y+1)$ in the next sum turns the first binomial coefficient into $s(s+1)\binom{y+1}{s+1}$ by the factorial formula. Hence

$$ \label{eq:fc-count}
\begin{split}
\binom{N}{n}\mathrm{E}\left[Y(Y+1)\right]
&=\sum_{y=s}^{N-n+s} y(y+1)\binom{y-1}{s-1}\binom{N-y}{n-s}\\
&=s(s+1)\sum_{y=s}^{N-n+s}\binom{y+1}{s+1}\binom{N-y}{n-s}\\
&=s(s+1)\binom{N+2}{n+2} \, .
\end{split}
$$

For the last equality, partition all $(n+2)$-element subsets of $\lbrace 1,\ldots,N+2\rbrace$ by the label $y+2$ at rank $s+2$. Each has $s+1$ labels below $y+2$ and $n-s$ above it. The two binomial coefficients count these choices, and each subset has a unique label at that rank.

Divide $\eqref{eq:fc-count}$ by $\binom{N}{n}$. The factorials of $N-n$ cancel, giving

$$ \label{eq:fc-moment}
\begin{split}
\mathrm{E}\left[Y(Y+1)\right]
&=s(s+1)\frac{(N+2)!\,n!}{N!\,(n+2)!}\\
&=\mu\,\frac{(s+1)(N+2)}{n+2} \, .
\end{split}
$$

Now [express the variance in terms of moments](/P/var-mean). Writing $N+2=(n+2)+(N-n)$ and $N+1=(n+1)+(N-n)$ explains the cancellation from the second to the third line.

$$ \label{eq:fc-var}
\begin{split}
\mathrm{Var}(Y)
&=\mathrm{E}\left[Y(Y+1)\right]-\mu-\mu^2\\
&=\frac{s(N+1)}{n+1}
\left(\frac{(s+1)(N+2)}{n+2}-1-\frac{s(N+1)}{n+1}\right)\\
&=\mu(N-n)\left(\frac{s+1}{n+2}-\frac{s}{n+1}\right)\\
&=\mu(N-n)\frac{(s+1)(n+1)-s(n+2)}{(n+1)(n+2)}\\
&=\frac{s(N+1)(n+1-s)(N-n)}{(n+1)^2(n+2)} \, .
\end{split}
$$

Substitution in $\eqref{eq:fc-reduce}$ gives $\eqref{eq:fc-result}$, including the census case $n=N$, when every sampled rank is fixed.
