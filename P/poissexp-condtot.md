---
layout: proof
mathjax: true

author: "15959130337-cmd (AI-assisted)"
affiliation: ""
e_mail: ""
date: 2026-11-30 12:00:00

title: "Conditional allocation of Poisson counts, given total count"
chapter: "Statistical Models"
section: "Count data"
topic: "Poisson distribution with exposure values"
theorem: "Conditional allocation given total"

sources:
  - authors: "Eugene Katsevich"
    year: 2022
    title: "STAT 9610 Lecture Notes"
    in: "University of Pennsylvania"
    pages: "Chapter 5, Poisson regression and the multinomial-Poisson connection"
    url: "https://katsevich-teaching.github.io/stat-9610-fall-2022/assets/lecture-notes.pdf"

proof_id: "P590"
shortcut: "poissexp-condtot"
username: "15959130337-cmd"
---


**Theorem:** Consider [independent Poisson counts with exposure values](/D/poissexp)

$$ \label{eq:poiss-exposure}
Y_i \sim \mathrm{Poiss}(\lambda x_i), \quad i=1,\ldots,n \; ,
$$

where the exposures $x_i>0$ are fixed and $\lambda>0$ is their common rate. Let $S=\sum_{i=1}^{n}Y_i$ and $E=\sum_{i=1}^{n}x_i$. For every non-negative integer $s$, the [conditional distribution](/D/dist-cond) of the counts given their total is [multinomial](/D/mult):

$$ \label{eq:condalloc}
(Y_1,\ldots,Y_n)^{\mathrm{T}}\mid S=s
\sim \mathrm{Mult}(s,p) \quad \text{with} \quad p = \left( \frac{x_1}{E}, \ldots , \frac{x_n}{E} \right) \; .
$$


**Proof:** For non-negative integers $y_1,\ldots,y_n$ with $\sum_{i=1}^{n} y_i=s$, [independence](/D/ind) and the [Poisson mass function](/P/poiss-pmf) give

$$ \label{eq:joint}
\begin{split}
\mathrm{Pr}(Y_1=y_1,\ldots,Y_n=y_n)
&=\prod_{i=1}^{n}\frac{\exp[-\lambda x_i](\lambda x_i)^{y_i}}{y_i!} \\
&=\exp[-\lambda E]\lambda^s\prod_{i=1}^{n}\frac{x_i^{y_i}}{y_i!} \; .
\end{split}
$$

To obtain the mass of $S$ at $s$, sum over all non-negative integer allocations with total $s$. The multinomial theorem gives

$$ \label{eq:normalizer}
\begin{split}
\sum_{y_1+\cdots+y_n=s}\prod_{i=1}^{n}\frac{x_i^{y_i}}{y_i!}
&=\frac{1}{s!}\sum_{y_1+\cdots+y_n=s}\frac{s!}{\prod_{i=1}^{n}y_i!}\prod_{i=1}^{n}x_i^{y_i} \\
&=\frac{\left(x_1+\cdots+x_n\right)^s}{s!} \\
&=\frac{E^s}{s!} \; .
\end{split}
$$

Thus, the total has [positive probability](/D/prob-ax)

$$ \label{eq:total}
\mathrm{Pr}(S=s)=\exp[-\lambda E]\lambda^s\frac{E^s}{s!}=\frac{\exp[-\lambda E](\lambda E)^s}{s!}>0 \; .
$$

For an allocation summing to $s$, the joint event in \eqref{eq:joint} implies $S=s$. Therefore, we get

$$ \label{eq:condmass}
\begin{split}
\mathrm{Pr}(Y_1=y_1,\ldots,Y_n=y_n\mid S=s)
&=\frac{\mathrm{Pr}(Y_1=y_1,\ldots,Y_n=y_n)}{\mathrm{Pr}(S=s)} \\
&=\frac{\exp[-\lambda E]\lambda^s\prod_{i=1}^{n}\frac{x_i^{y_i}}{y_i!}}{\exp[-\lambda E]\lambda^s E^s/s!} \\
&=\frac{s!}{\prod_{i=1}^{n}y_i!}\prod_{i=1}^{n}\left(\frac{x_i}{E}\right)^{y_i} \; .
\end{split}
$$

The conditional mass is zero outside the non-negative integer allocations summing to $s$. Thus, \eqref{eq:condmass} corresponds to the multinomial mass function of the distribution in \eqref{eq:condalloc}. In particular, the common rate $\lambda$ cancels out. If $s=0$, the only possible allocation is the all-zero vector.