---
layout: proof
mathjax: true

author: "OpenAI Codex for apolmig"
affiliation: ""
e_mail: ""
date: 2026-11-30 01:35:00

title: "Probability of a shared birthday"
chapter: "Statistical Models"
section: "Count data"
topic: "Other data sets"
theorem: "Birthday problem"

sources:
  - authors: "Charles M. Grinstead and J. Laurie Snell"
    year: 2005
    title: "Grinstead and Snell's Introduction to Probability"
    in: "Electronic edition, version 3.0.2"
    pages: "Section 3.1, Example 3.3, pp. 77-78"
    url: "https://math.dartmouth.edu/~prob/prob/OLD/prob.pdf#page=85"

proof_id: "P588"
shortcut: "bday-prob"
username: "apolmig"
---


**Theorem:** Suppose that $n$ people have [independent](/D/ind) birthdays, each uniformly distributed over the same $m$ possible dates, where $m \geq 1$ and $n \geq 0$ are integers. Let $B_n$ be the event that at least two people have the same birthday. Then,

$$ \label{eq:bday-prob}
p(B_n) =
\begin{cases}
1 - \dfrac{m!}{(m-n)!\,m^n} & \text{if } 0 \leq n \leq m,\\[6pt]
1 & \text{if } n > m \; .
\end{cases}
$$


**Proof:** For $n \leq m$, consider the [complement](/P/prob-comp) of $B_n$, denoted as $\overline{B_n}$. It consists of the ordered lists of $n$ birthdays in which every date is different. Independence and uniformity give each of the $m^n$ ordered lists the same probability.

After $j$ distinct dates have been assigned, there are $m-j$ choices for the next date that keep all birthdays distinct. Multiplying the numbers of choices gives

$$ \label{eq:bday-distinct}
\begin{split}
p(\overline{B_n})
&= \frac{\prod_{j=0}^{n-1}(m-j)}{m^n} \\
&= \frac{m!}{(m-n)!\,m^n} \; .
\end{split}
$$

For $n=0$, the product is empty and equals one. Taking the complement gives the first case of \eqref{eq:bday-prob}. For $n>m$, there are more people than dates, so a shared birthday [is certain](/D/almost-sure).

For example, with $m=365$ as well as $n=22$ and $n=23$, we have $p(B_{22}) \approx 0.4757$ and $p(B_{23}) \approx 0.5073$. A shared birthday persists when another person joins the group, so 23 is the smallest group size for which the probability exceeds $1/2$ under this model.