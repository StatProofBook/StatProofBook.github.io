---
layout: proof
mathjax: true

author: "Emptybiu"
affiliation: ""
e_mail: ""
date: 2026-12-19 19:01:00

title: "Relationship between correlation and conditional probability"
chapter: "General Theorems"
section: "Probability theory"
topic: "Correlation"
theorem: "Correlation and conditional probability"

sources:
  - authors: "Graham Kemp and grand_chat"
    year: 2016
    title: "From correlation coefficient to conditional probability"
    in: "Mathematics Stack Exchange"
    pages: "Answers of 21 April 2016"
    url: "https://math.stackexchange.com/questions/1751950/from-correlation-coefficient-to-conditional-probability"
  - authors: "O'Donnell, R."
    year: 2021
    title: "Analysis of Boolean Functions"
    pages: "Sheppard's formula, chapters 5 and 11"
    url: "https://www.cs.cmu.edu/~odonnell/papers/Analysis-of-Boolean-Functions-by-Ryan-ODonnell.pdf"

proof_id: "P650"
shortcut: "corr-prob"
username: "Emptybiu"
---


**Theorem:** Let $A$ and $B$ be events with probabilities $a=p(A)$ and $b=p(B)$ in $(0,1)$. Write $r$ for the [correlation](/D/corr) of their [indicators](/D/ind-fct). Then the [conditional probability](/D/prob-cond) of $A$ given $B$ is

$$ \label{eq:corr-prob}
p(A \mid B) = a + r \sqrt{\frac{a(1-a)(1-b)}{b}} \; .
$$

In particular, if $a=b=1/2$, this probability is $(1+r)/2$.

Now let $(X_1,Y_1)$ and $(X_2,Y_2)$ be independent copies of a jointly normal pair with positive marginal variances and correlation $\rho$. For $A=\{X_1>X_2\}$ and $B=\{Y_1>Y_2\}$,

$$ \label{eq:corr-prob-normal}
p(A \mid B) = \frac{1}{2} + \frac{\arcsin \rho}{\pi}
\quad \text{and} \quad
r = \frac{2}{\pi}\arcsin \rho \; .
$$


**Proof:** The indicators have means $a,b$ and variances $a(1-a),b(1-b)$, since each equals its square. Their product is the indicator of $A \cap B$. Thus

$$ \label{eq:corr-prob-cov}
r\sqrt{a(1-a)b(1-b)}
= p(A \cap B)-ab
= b\bigl(p(A \mid B)-a\bigr) \; .
$$

Dividing by $b$ gives \eqref{eq:corr-prob}. For fixed marginals, a proposed $r$ is attainable exactly when $c=ab+r\sqrt{a(1-a)b(1-b)}$ satisfies

$$ \label{eq:corr-prob-range}
\max(0,a+b-1) \leq c \leq \min(a,b) \; .
$$

Indeed, the four cells of the joint law must have masses $c,a-c,b-c,1-a-b+c$. These sum to one and are all nonnegative precisely under \eqref{eq:corr-prob-range}, so they also construct a law attaining $r$.

For the normal pair, subtracting the independent copy doubles the covariance matrix and cancels the means. Hence both differences are positive with probability $1/2$ each. After division by their respective standard deviations, the differences have the same joint law as

$$ \label{eq:corr-prob-rotation}
\bigl(U,\,U\cos\theta+V\sin\theta\bigr),
\qquad \theta=\arccos\rho \in [0,\pi] \; ,
$$

where $U,V$ are independent standard normal variables. Both vectors are jointly normal with zero means, unit variances and correlation $\rho$, including at $\rho=\pm1$.

The density of $(U,V)$ depends only on its distance from the origin, so its angle is uniform on a full circle. Positivity of the first coordinate in \eqref{eq:corr-prob-rotation} selects a semicircle centered at angle zero. Positivity of the second selects a semicircle centered at $\theta$. Their intersection has angular length $\pi-\theta$. Conditioning on the second semicircle therefore gives $(\pi-\theta)/\pi$. Using $\arccos\rho=\pi/2-\arcsin\rho$ and the equal-marginal case of \eqref{eq:corr-prob} proves \eqref{eq:corr-prob-normal}.

For example, a correlation of $0.30$ between the two comparison indicators gives a conditional probability of $0.65$. A correlation of $0.30$ between the underlying normal measurements gives approximately $0.597$.
