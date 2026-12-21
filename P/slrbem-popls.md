---
layout: proof
mathjax: true

author: "Kenneth Petrykowski"
affiliation: "University of Warsaw"
e_mail: "kenneth.petrykowski@gmail.com"
date: 2026-11-24 21:23:47

title: "Population least squares under the Berkson error model in simple linear regression"
chapter: "Statistical Models"
section: "Univariate normal data"
topic: "Simple linear regression"
theorem: "Population least squares under the Berkson error model"

sources:
  - authors: "Emmanuel Lesaffre, Andrew B. Lawson"
    year: 2012
    title: "Measurement error"
    in: "Bayesian Biostatistics"
    pages: "Section 13.1.2, pp. 376-378"
  - authors: "Fumio Hayashi"
    year: 2000
    title: "Least Squares Projection"
    in: "Econometrics"
    pages: "Section 2.9, pp. 138-139, Propositions 2.7-2.8"

proof_id: "P583"
shortcut: "slrbem-popls"
username: "kjpetrykowski"
---


**Theorem:** Let $W$ be the assigned exposure, let $X=W+U$ be the true exposure and let $Y=\alpha+\beta X+\varepsilon$ be the outcome, where [$\alpha$ and $\beta$ are fixed real numbers](/D/slr-bem). Assume that $W,U,\varepsilon$ are [mutually independent](/D/ind) with [finite variances](/D/var). The errors $U$ and $\varepsilon$ have [mean zero](/D/mean) and variances $\tau^2$ and $\sigma^2$, respectively.

Let $a$ and $b$ be any real numbers. The line $a+bW$ predicts the outcome from the assigned exposure using [intercept $a$ and slope $b$](/D/slr). Its population [mean squared prediction error](/D/mse) is

$$ \label{eq:population-risk}
R(a,b)=\mathrm{E}[(Y-a-bW)^2] \; .
$$

If $\mathrm{Var}(W)>0$, the unique minimizing pair is $(a,b)=(\alpha,\beta)$. If $\mathrm{Var}(W)=0$ and $W=w\_0$ [with probability one](/D/almost-sure), the minimizing pairs are those for which $a+bw\_0=\alpha+\beta w\_0$.


**Proof:** Substituting $X=W+U$ into the outcome equation gives $Y=\alpha+\beta W+V$, where $V=\beta U+\varepsilon$. The [conditional-moments proof for the Berkson model](/P/slrbem-meanvar) shows that $V$ is independent of $W$, has mean zero and has variance $\beta^2\tau^2+\sigma^2$.

For any candidate line, define $D$ as the difference between the conditional mean $\alpha+\beta W$ and the prediction $a+bW$, i.e. let $D=\alpha-a+(\beta-b)W$. Then, $Y-a-bW=D+V$. Since $W$ is independent of $V$ and $D$ is a function of $W$, $D$ is independent of $V$ and

$$ \label{eq:cross-term}
\mathrm{E}(DV)=\mathrm{E}(D)\mathrm{E}(V)=0 \; .
$$

For the expectation of $(Y-a-bW)^2$, expanding the square gives

$$ \label{eq:least-squares-first}
\begin{split}
\mathrm{E}[(Y-a-bW)^2]
&=\mathrm{E}[(D+V)^2]\\
&=\mathrm{E}(D^2)+2\mathrm{E}(DV)+\mathrm{E}(V^2)\\
&=\mathrm{E}(D^2)+\beta^2\tau^2+\sigma^2 \; .
\end{split}
$$

For the expectation and variance of $D$, we have

$$ \label{eq:candidate-moments}
\begin{split}
\mathrm{E}(D)&=\alpha-a+(\beta-b)\mathrm{E}(W),\\
\mathrm{Var}(D)&=(\beta-b)^2\mathrm{Var}(W) \; .
\end{split}
$$

Thus, [using the identity](/P/var-mean) $\mathrm{E}(D^2)=\mathrm{E}(D)^2+\mathrm{Var}(D)$, the mean squared error is

$$ \label{eq:least-squares}
R(a,b) = [\alpha-a+(\beta-b)\mathrm{E}(W)]^2 + (\beta-b)^2\mathrm{Var}(W) + \beta^2\tau^2+\sigma^2 \; .
$$

The first two terms are non-negative, and both are zero at $(a,b)=(\alpha,\beta)$. The smallest possible value of $R(a,b)$ is therefore $\beta^2\tau^2+\sigma^2$. When $\mathrm{Var}(W)>0$, the second term is zero only if $b=\beta$. With $b=\beta$, the first term reduces to $(\alpha-a)^2$, which is zero only if $a=\alpha$. This proves uniqueness of the solution.

If instead $W=w\_0$ with probability one, \eqref{eq:least-squares} reduces to

$$ \label{eq:constant-exposure-risk}
R(a,b)=[(\alpha+\beta w_0)-(a+bw_0)]^2+\beta^2\tau^2+\sigma^2 \; .
$$

Then, every line through the point $(w\_0,\alpha+\beta w\_0)$ gives the same optimal prediction at the only assigned exposure $W = w\_0$. In that case, the slope parameter can be chosen freely.