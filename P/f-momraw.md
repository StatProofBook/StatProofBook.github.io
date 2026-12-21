---
layout: proof
mathjax: true

author: "yuyu-yu-yu (with OpenAI Codex)"
affiliation: ""
e_mail: ""
date: 2026-12-19 22:07:38

title: "Real power moments of the F-distribution"
chapter: "Probability Distributions"
section: "Univariate continuous distributions"
topic: "F-distribution"
theorem: "Real power moments"

sources:
  - authors: "Askey, R. A. and Roy, R."
    year: 2010
    title: "Gamma Function"
    in: "NIST Digital Library of Mathematical Functions"
    pages: "eq. 5.12.1"
    url: "https://dlmf.nist.gov/5.12#E1"

proof_id: "P597"
shortcut: "f-momraw"
username: "yuyu-yu-yu"
---


**Theorem:** Let $X$ follow an [F-distribution](/D/f) with [degrees of freedom](/D/dof) $\nu_1,\nu_2>0$. Write $a=\nu_1/2$ and $b=\nu_2/2$. For real $r$, the [expected value](/D/mean) of $X^r$ is finite if and only if $-a<r<b$. In this interval,

$$ \label{eq:f-momraw}
\mathrm{E}[X^r] =
\left(\frac{b}{a}\right)^r
\frac{\Gamma(a+r)\Gamma(b-r)}{\Gamma(a)\Gamma(b)} \; .
$$

For positive integer $r$, this gives the [raw moments](/D/mom-raw). In particular, the [mean](/D/mean) and [variance](/D/var), when finite, are

$$ \label{eq:f-momraw-summary}
\begin{split}
\mathrm{E}[X] &= \frac{\nu_2}{\nu_2-2} \qquad (\nu_2>2) \; , \\
\mathrm{Var}(X) &=
\frac{2\nu_2^2(\nu_1+\nu_2-2)}{\nu_1(\nu_2-2)^2(\nu_2-4)}
\qquad (\nu_2>4) \; .
\end{split}
$$


**Proof:** By the [relationship between the F and beta distributions](/P/beta-f),

$$ \label{eq:f-momraw-transform}
Y = \frac{aX}{b+aX} \sim \mathrm{Bet}(a,b) \; .
$$

Since $0<Y<1$ with probability one, we can solve $bY=aX(1-Y)$ for $X$. This gives

$$ \label{eq:f-momraw-power}
X^r = \left(\frac{b}{a}\right)^r Y^r(1-Y)^{-r} \; .
$$

Integrating this nonnegative function against the [beta density](/P/beta-pdf) gives

$$ \label{eq:f-momraw-integral}
\begin{split}
\mathrm{E}[X^r]
&= \frac{(b/a)^r}{\mathrm{B}(a,b)}
\int_0^1 y^r (1-y)^{-r} y^{a-1}(1-y)^{b-1} \, \mathrm{d}y \\
&= \frac{(b/a)^r}{\mathrm{B}(a,b)}
\int_0^1 y^{a+r-1}(1-y)^{b-r-1} \, \mathrm{d}y \; .
\end{split}
$$

Near zero, the second factor tends to one, so the integral converges there exactly when $a+r-1>-1$. Near one, the first factor tends to one, so the corresponding condition is $b-r-1>-1$. Equality at either endpoint gives logarithmic divergence. Thus the integral is infinite outside $-a<r<b$.

Inside this interval the integral is Euler's beta integral $\mathrm{B}(a+r,b-r)$. Both pairs of arguments sum to $a+b$, so the beta-gamma identity gives

$$ \label{eq:f-momraw-beta}
\frac{\mathrm{B}(a+r,b-r)}{\mathrm{B}(a,b)}
= \frac{\Gamma(a+r)\Gamma(b-r)}{\Gamma(a+b)}
  \frac{\Gamma(a+b)}{\Gamma(a)\Gamma(b)} \; .
$$

Substituting into \eqref{eq:f-momraw-integral} proves \eqref{eq:f-momraw}. For $r=1,2$, applying $\Gamma(z+1)=z\Gamma(z)$ gives

$$ \label{eq:f-momraw-first}
\begin{split}
\mathrm{E}[X] &= \frac{b}{a}\frac{a}{b-1}
= \frac{b}{b-1} \qquad (b>1) \; , \\
\mathrm{E}[X^2] &= \frac{b^2}{a^2}
\frac{a(a+1)}{(b-1)(b-2)}
= \frac{b^2(a+1)}{a(b-1)(b-2)} \qquad (b>2) \; .
\end{split}
$$

For $b>2$, the [variance identity](/P/var-mean) now yields

$$ \label{eq:f-momraw-variance}
\begin{split}
\mathrm{Var}(X)
&= \mathrm{E}[X^2] - \mathrm{E}[X]^2 \\
&= \frac{b^2[(a+1)(b-1)-a(b-2)]}{a(b-1)^2(b-2)} \\
&= \frac{b^2(a+b-1)}{a(b-1)^2(b-2)} \; .
\end{split}
$$

Replacing $a$ and $b$ by $\nu_1/2$ and $\nu_2/2$ gives \eqref{eq:f-momraw-summary}.
