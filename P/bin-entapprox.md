---
layout: proof
mathjax: true

author: "apolmig with Codex (AI agent)"
affiliation: ""
e_mail: ""
date: 2026-11-30 02:33:00

title: "Approximate entropy of the binomial distribution"
chapter: "Probability Distributions"
section: "Univariate discrete distributions"
topic: "Binomial distribution"
theorem: "Approximate Shannon entropy"

sources:
  - authors: "Jacek Cichoń and Zbigniew Gołębiewski"
    year: 2012
    title: "On Bernoulli Sums and Bernstein Polynomials"
    in: "Discrete Mathematics and Theoretical Computer Science Proceedings"
    pages: "AQ, pp. 179-190, Theorem 1"
    doi: "10.46298/dmtcs.2993"
    url: "https://dmtcs.episciences.org/2993"
  - authors: "Wassily Hoeffding"
    year: 1963
    title: "Probability inequalities for sums of bounded random variables"
    in: "Journal of the American Statistical Association"
    pages: "vol. 58, no. 301, pp. 13-30, Theorem 2"
    doi: "10.1080/01621459.1963.10500830"
    url: "https://doi.org/10.1080/01621459.1963.10500830"
  - authors: "NIST Digital Library of Mathematical Functions"
    year: "????"
    title: "Asymptotic expansions"
    pages: "Section 5.11(i)-(ii), equation 5.11.1"
    url: "https://dlmf.nist.gov/5.11"

proof_id: "P598"
shortcut: "bin-entapprox"
username: "apolmig"
---


**Theorem:** Let $X$ have the [binomial distribution](/D/bin) with parameters $n$ and fixed $0 \lt p \lt 1$. Set $q = 1-p$, $v=pq$ and $d=q-p$. As $n \to \infty$, the [Shannon entropy](/D/ent) in nats satisfies

$$ \label{eq:bin-entapprox}
\mathrm{H}(X)=\frac{1}{2}\ln(2\pi e n v)-\frac{d^2}{12nv}+O(n^{-2}) \; .
$$

The [entropy in bits](/P/bin-ent) is obtained by dividing the result by $\ln 2$. At $p = 1/2$, the second term disappears.


**Proof:** Write $f_n(k)$ for the [binomial mass function](/P/bin-pmf) at number of successes $k$ out of number of trials $n$. Let $Y=X/n$ and $U=Y-p$. We will average $-\ln f_n(X)$ using an expansion near $p$. Set $\delta=\min(p,q)/2$ and $A = \left\lbrace \left\vert U \right\vert \leq \delta \right\rbrace$. Define $A^c$ as the [complement](/P/prob-comp) of $A$. Write $\mathrm{E}_A$ for integration over $A$ without dividing by its probability.

Tail bound: Represent $X$ as a sum of $n$ independent Bernoulli variables $B_i$ for $i=1,\ldots,n$. Hoeffding's inequality for independent variables in $[0,1]$ bounds the upper tail of their mean by $\exp[-2n\delta^2]$. Applying it to $1-B_i$ bounds the lower tail. Since $\binom{n}{k} \geq 1$ and $f_n(k)\geq\min(p,q)^n$, we have

$$ \label{eq:be-tail}
\begin{split}
\mathrm{Pr}(A^c)&\leq 2\exp[-2n\delta^2] \; ,\\
0\leq\mathrm{E}_{A^c}[-\ln f_n(X)]
&\leq n\ln(1/\min(p,q))\,\mathrm{Pr}(A^c)\\
&\leq 2n\ln(1/\min(p,q))\exp[-2n\delta^2] \; .
\end{split}
$$

This is smaller than any fixed inverse power of $n$ asymptotically.

Central range: By [Stirling's series and its error bound](https://dlmf.nist.gov/5.11#ii), we obtain for integers $s \geq 1$

$$ \label{eq:be-stirling}
\ln(s!)=(s+\frac{1}{2})\ln s-s+c+\frac{1}{12s}+R_s, \quad
c=\frac{1}{2}\ln(2\pi),\quad \left\vert R_s \right\vert\leq\frac{1}{360s^3} \; .
$$

Let $l=n-k$, $y=k/n$ and $z = 1-y$. On $A$, both $k$ and $l$ are at least $n\delta$. Thus, $\left\vert R_k+R_l-R_n \right\vert\leq(2\delta^{-3}+1)/(360n^3)$ uniformly. Substituting all three factorials gives

$$ \label{eq:be-substitute}
\begin{split}
 -\ln f_n(k)
&=\ln(k!)+\ln(l!)-\ln(n!)-k\ln p-l\ln q\\
&=(k+\frac{1}{2})\ln k-k+c+\frac{1}{12k}+R_k\\
&\quad+(l+\frac{1}{2})\ln l-l+c+\frac{1}{12l}+R_l\\
&\quad-(n+\frac{1}{2})\ln n+n-c-\frac{1}{12n}-R_n\\
&\quad-k\ln p-l\ln q\\
&=k\ln\frac{k}{np}+l\ln\frac{l}{nq}+\frac{1}{2}\ln\frac{2\pi kl}{n}\\
&\quad+\frac{1}{12}\left(\frac1k+\frac1l-\frac1n\right)+O(n^{-3})\\
&=nD(y)+\frac{1}{2}\ln(2\pi n)+\frac{1}{2} g(y)+\frac{r(y)}{12n}+O(n^{-3})
\end{split}
$$

where

$$ \label{eq:be-functions}
D(y)=y\ln\frac{y}{p}+z\ln\frac{z}{q},\quad
g(y)=\ln(yz),\quad r(y)=\frac1y+\frac1z-1 \; .
$$

Moments: Let $Z_i=B_i-p$ and $m_j=\mathrm{E}(Z_i^j)$. The two values of $Z_i$ are $q$ and $-p$ with probabilities $p$ and $q$. Hence

$$ \label{eq:be-bernoulli}
\begin{split}
m_1&=pq-qp=0,\\
m_2&=pq^2+qp^2=v,\\
m_3&=pq^3-qp^3=v(q^2-p^2)=vd,\\
m_4&=pq^4+qp^4=v(q^3+p^3)=v(1-3v) \; .
\end{split}
$$

Expand $n^j U^j=(\sum_i Z_i)^j$. Independence and $m_1 = 0$ eliminate every term in which some index occurs once. For the fourth power, there are $n$ ways to use one index four times. Each unordered pair of distinct indices gives $\binom{4}{2} = 6$ arrangements. Therefore,

$$ \label{eq:be-four}
\begin{split}
\mathrm{E}(U)  &=0,\\
\mathrm{E}(U^2)&=\frac{nm_2}{n^2}=\frac vn,\\
\mathrm{E}(U^3)&=\frac{nm_3}{n^3}=\frac{vd}{n^2},\\
\mathrm{E}(U^4)&=\frac{nm_4+6\binom{n}{2}m_2^2}{n^4}=\frac{3v^2}{n^2}+\frac{v(1-6v)}{n^3} \; .
\end{split}
$$

The surviving multiplicities for degree five are $5$ and $3+2$. For degree six they are $6$, $4+2$, $3+3$ and $2+2+2$. Distinct multiplicities specify an ordered pair of indices. For equal multiplicities, choose the indices without order. Counting the arrangements of the positions gives

$$ \label{eq:be-six}
\begin{split}
n^5\mathrm{E}(U^5)&=nm_5+\binom{5}{2}n(n-1)m_3 m_2=O(n^2),\\
n^6\mathrm{E}(U^6)&=nm_6+\binom{6}{2}n(n-1)m_4 m_2+\binom{6}{3}\binom{n}{2}m_3^2+\frac{6!}{(2!)^3}\binom{n}{3}m_2^3=O(n^3) \; .
\end{split}
$$

Dividing by $n^5$ and $n^6$ gives $O(n^{-3})$ in each case. The fifth moment here is signed. The sixth equals the sixth absolute moment and controls the Taylor remainder. Since $\vert U \vert \leq 1$, replacing any of these moments by its integral over $A$ costs at most $\mathrm{Pr}(A^c)$.

Taylor expansions: All required derivatives are bounded on $[p-\delta,p+\delta]$. As $z = 1-y$, differentiating with respect to $y$ gives the following:

$$ \label{eq:be-derivs-D}
\begin{split}
D^{\prime}(y)&=\ln(yq/(zp)) \; ,\\
D^{\prime\prime}(y)&=1/y+1/z \; ,\\
D^{\prime\prime\prime}(y)&=-1/y^2+1/z^2 \; ,\\
D^{(4)}(y)&=2/y^3+2/z^3 \; ,\\
D^{(5)}(y)&=-6/y^4+6/z^4 \; ,\\
D^{(6)}(y)&=24/y^5+24/z^5 \; ,
\end{split}
$$

$$ \label{eq:be-derivs-g}
\begin{split}
g^{\prime}(y)&=1/y-1/z, \; ,\\
g^{\prime\prime}(y)&=-1/y^2-1/z^2, \; ,\\
g^{\prime\prime\prime}(y)&=2/y^3-2/z^3 \; ,
\end{split}
$$

$$ \label{eq:be-derivs-r}
r^{\prime}(y)=-1/y^2+1/z^2 \; .
$$

Since $D(p) = D^{\prime}(p) = 0$ and $p^3+q^3 = 1-3v$, we obtain on $A$ that

$$ \label{eq:be-taylor}
\begin{split}
D(p+U)&=\frac{U^2}{2v}-\frac{dU^3}{6v^2}+\frac{(1-3v)U^4}{12v^3}+\frac{D^{(5)}(p)U^5}{120}+O(U^6) \; ,\\
g(p+U)&=\ln v+\frac{dU}{v}-\frac{(1-2v)U^2}{2v^2}+\frac{g^{\prime\prime\prime}(p)U^3}{6}+O(U^4) \; ,\\
r(p+U)&=\frac{1-v}{v}-\frac{dU}{v^2}+O(U^2) \; .
\end{split}
$$

Using $\eqref{eq:be-four}$ and $\eqref{eq:be-six}$, the fifth and sixth powers contribute $O(n^{-2})$ after multiplication by $n$. Thus,

$$ \label{eq:be-average}
\begin{split}
  n\mathrm{E}_A[D(Y)]
&=n\left[\frac{v/n}{2v}-\frac{d(vd/n^2)}{6v^2}+\frac{(1-3v)3v^2}{12v^3n^2}\right]+O(n^{-2})\\
&=\frac12+\frac{-2d^2+3(1-3v)}{12nv}+O(n^{-2})\\
&=\frac12+\frac{1-v}{12nv}+O(n^{-2}) \; ,\\
  \frac{1}{2}\mathrm{E}_A[g(Y)]
&=\frac{1}{2}\ln v-\frac{1-2v}{4v^2}\frac vn+O(n^{-2}) \; ,\\
  \frac{\mathrm{E}_A[r(Y)]}{12n}
&=\frac{1}{12n}\left[\frac{1-v}{v}+O(n^{-1})\right] \; .
\end{split}
$$

Here $d^2 = 1-4v$. Replacing $\mathrm{Pr}(A)$ by $1$ in the constant term $\frac{1}{2}\ln(2\pi n)$ changes its contribution by $O(\ln(n)\mathrm{Pr}(A^c))$ which is exponentially small. Combining these three contributions with the constant term of $\eqref{eq:be-substitute}$ and the tail bound $\eqref{eq:be-tail}$ gives

$$ \label{eq:be-finish}
\begin{split}
\mathrm{H}(X)
&=\frac{1}{2}\ln(2\pi n)+\frac{1}{2}+\frac{1}{2}\ln v+\frac{(1-v)-3(1-2v)+(1-v)}{12nv}+O(n^{-2})\\
&=\frac{1}{2}\ln(2\pi e n v)+\frac{4v-1}{12nv}+O(n^{-2})\\
&=\frac{1}{2}\ln(2\pi e n v)-\frac{(1-2p)^2}{12nv}+O(n^{-2}) \; .
\end{split}
$$

Dividing by $\ln 2$ gives the entropy in bits, because $\log_2 x = \ln x/\ln 2$. At either endpoint $p = 0$ or $p = 1$, the law is degenerate, such that [the entropy is zero by definition](/D/ent).