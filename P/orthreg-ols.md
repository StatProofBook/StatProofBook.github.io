---
layout: proof
mathjax: true

author: "yuyu-yu-yu (with OpenAI Codex)"
affiliation: ""
e_mail: ""
date: 2026-11-29 22:00:00

title: "Ordinary least squares for orthogonal regression"
chapter: "Statistical Models"
section: "Univariate normal data"
topic: "Simple linear regression"
theorem: "Least-squares regression line for orthogonal regression"

sources:
  - authors: "C.M. Shakarji"
    year: 1998
    title: "Least-Squares Fitting Algorithms of the NIST Algorithm Testing System"
    in: "Journal of Research of the National Institute of Standards and Technology"
    pages: "103(6), 633–641, Section 2.2"
    url: "https://pmc.ncbi.nlm.nih.gov/articles/PMC4890955/"
    doi: "10.6028/jres.103.043"

proof_id: "P585"
shortcut: "orthreg-ols"
username: "yuyu-yu-yu"
---


**Theorem:** Let $z_i=(x_i,y_i)^\mathrm{T}$, $i=1,\ldots,n$, be paired [observations](/D/data) in the Euclidean plane, with $n \geq 1$. Write $\bar{z}=(\bar{x},\bar{y})^\mathrm{T}$ for their centroid and define the scatter matrix

$$ \label{eq:orthreg-ols-scatter}
S=\sum_{i=1}^n (z_i-\bar{z})(z_i-\bar{z})^\mathrm{T} =
\begin{pmatrix} s_x^2 & c_{xy} \\ c_{xy} & s_y^2 \end{pmatrix}.
$$

A line [minimizes the sum of squared perpendicular distances to the points](/D/orthreg), if and only if it passes through $\bar{z}$ and its direction is an eigenvector of $S$ for the largest eigenvalue. The minimum sum equals the smallest eigenvalue of $S$.

When $c_{xy} \neq 0$, the [minimizing line](/D/regline) is $y=\bar{y}+b(x-\bar{x})$, where

$$ \label{eq:orthreg-ols-slope}
b=\frac{s_y^2-s_x^2+\sqrt{(s_x^2-s_y^2)^2 + 4 c_{xy}^2}}{2 c_{xy}}.
$$

When $c_{xy}=0$, the line is horizontal, if $s_x^2>s_y^2$, and vertical, if $s_y^2>s_x^2$. If $s_x^2=s_y^2$ as well, every line through the centroid is a minimizer.


**Proof:** We represent a line by $v^\mathrm{T} z = c$, where its normal vector $v$ has unit length. The signed perpendicular distance of $z_i$ from this line is $v^\mathrm{T} z_i - c$. Centering at $\bar{z}$ gives

$$ \label{eq:orthreg-ols-center}
\begin{split}
\sum_{i=1}^n(v^\mathrm{T} z_i-c)^2
&=\sum_{i=1}^n\bigl[v^\mathrm{T}(z_i-\bar{z})+(v^\mathrm{T}\bar{z}-c)\bigr]^2 \\
&=v^\mathrm{T} S v+2(v^\mathrm{T}\bar{z}-c)v^\mathrm{T}\sum_{i=1}^n(z_i-\bar{z})+n(v^\mathrm{T}\bar{z}-c)^2 \\
&=v^\mathrm{T} S v+n(v^\mathrm{T}\bar{z}-c)^2
\end{split}
$$

where the the second summand disappears because $\sum_{i=1}^n(z_i-\bar{z})=0$. For each $v$, the unique minimizing offset is $c=v^\mathrm{T}\bar{z}$.

Take an orthonormal eigenbasis $u_1,u_2$ of the real [symmetric matrix](/P/covmat-symm) $S$, with eigenvalues $\lambda_1\geq\lambda_2$. Write $v = a_1 u_1 + a_2 u_2$ in this basis. Since $v$ has unit length, $a_1^2+a_2^2=1$, and the objective function for minimizing the offset is

$$ \label{eq:orthreg-ols-minimum}
\begin{split}
v^\mathrm{T} S v
&=\lambda_1 a_1^2+\lambda_2 a_2^2 \\
&=\lambda_2+(\lambda_1-\lambda_2)a_1^2 \; .
\end{split}
$$

Since $(\lambda_1-\lambda_2)a_1^2 \geq 0$, the minimum is $\lambda_2$. For distinct eigenvalues, the normal vector lies in the $\lambda_2$ eigenspace, so the line points along the $\lambda_1$ eigenspace. For equal eigenvalues, every direction works.

If $c_{xy} \neq 0$, neither coordinate axis is an eigendirection. Write a direction vector for the minimizing line as $(1,b)^\mathrm{T}$. The first row of its eigenvector equation is

$$ \label{eq:orthreg-ols-first}
s_x^2 + c_{xy}b = \lambda_1 \; .
$$

The characteristic equation is

$$ \label{eq:orthreg-ols-charpoly}
\begin{split}
0&=\det(S-\lambda I_2) \\
 &=(s_x^2-\lambda)(s_y^2-\lambda) - c_{xy}^2 \\
 &=\lambda^2-(s_x^2+s_y^2)\lambda + s_x^2 s_y^2 - c_{xy}^2 \; .
\end{split}
$$

Its larger root is

$$ \label{eq:orthreg-ols-lambda}
\lambda_1=\tfrac12\!\left(s_x^2+s_y^2+
\sqrt{(s_x^2-s_y^2)^2 + 4 c_{xy}^2}\right).
$$

Solving \eqref{eq:orthreg-ols-first} for $b$ and substituting this root gives

$$ \label{eq:orthreg-ols-slope-proof}
\begin{split}
b&=\frac{\lambda_1-s_x^2}{c_{xy}} \\
 &=\frac{s_y^2-s_x^2+\sqrt{(s_x^2-s_y^2)^2 + 4 c_{xy}^2}}{2 c_{xy}} \; ,
\end{split}
$$

as stated in \eqref{eq:orthreg-ols-slope}. If $c_{xy}=0$, $S$ is diagonal and its largest eigenspace gives precisely the remaining cases above.