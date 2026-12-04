---
layout: proof
mathjax: true

author: "yuyu-yu-yu (with OpenAI Codex)"
date: 2026-11-29 22:00:00

title: "Least-squares line for orthogonal regression"
chapter: "Statistical Models"
section: "Univariate normal data"
topic: "Orthogonal regression"
theorem: "Orthogonal least-squares line"

sources:
  - authors: "C.M. Shakarji"
    year: 1998
    title: "Least-Squares Fitting Algorithms of the NIST Algorithm Testing System"
    in: "Journal of Research of the National Institute of Standards and Technology"
    pages: "103(6), 633–641, Section 2.2"
    url: "https://pmc.ncbi.nlm.nih.gov/articles/PMC4890955/"
    doi: "10.6028/jres.103.043"

proof_id: "P574"
shortcut: "or-ols"
username: "yuyu-yu-yu"
---

**Theorem:** Let $z_i=(x_i,y_i)^\top$, $i=1,\ldots,n$, be points in the Euclidean plane, with $n\geq 1$. Write $\bar z=(\bar x,\bar y)^\top$ for their centroid and define the scatter matrix

$$ \label{eq:or-ols-scatter}
S=\sum_{i=1}^n (z_i-\bar z)(z_i-\bar z)^\top =
\begin{pmatrix}S_{xx}&S_{xy}\\S_{xy}&S_{yy}\end{pmatrix}.
$$

A line minimizes the sum of **squared perpendicular distances** to the points if and only if it passes through $\bar z$ and its direction is an eigenvector of $S$ for the largest eigenvalue. The minimum sum equals the smaller eigenvalue.

When $S_{xy}\ne 0$, the minimizing line is $y=\bar y+b(x-\bar x)$, where

$$ \label{eq:or-ols-slope}
b=\frac{S_{yy}-S_{xx}+\sqrt{(S_{xx}-S_{yy})^2+4S_{xy}^2}}{2S_{xy}}.
$$

When $S_{xy}=0$, the line is horizontal if $S_{xx}>S_{yy}$ and vertical if $S_{yy}>S_{xx}$. If $S_{xx}=S_{yy}$ as well, every line through the centroid is a minimizer.

**Proof:** Represent a line by $v^\top z=c$, where its normal $v$ has unit length. The signed perpendicular distance of $z_i$ from this line is $v^\top z_i-c$. Centering at $\bar z$ gives

$$ \label{eq:or-ols-center}
\sum_{i=1}^n(v^\top z_i-c)^2
= v^\top S v+n(v^\top\bar z-c)^2,
$$

since $\sum_i(z_i-\bar z)=0$. For each $v$, the unique minimizing offset is $c=v^\top\bar z$.

Take an orthonormal eigenbasis of the real symmetric matrix $S$, with eigenvalues $\lambda_1\geq\lambda_2$. If $v$ has coordinates $(v_1,v_2)$ in this basis, its objective is $\lambda_2+(\lambda_1-\lambda_2)v_1^2$. Thus the minimum is $\lambda_2$. For distinct eigenvalues the normal lies in the $\lambda_2$ eigenspace, so the line points along the $\lambda_1$ eigenspace. For equal eigenvalues every direction works.

If $S_{xy}\ne0$, neither coordinate axis is an eigendirection. Write a direction vector for the minimizing line as $(1,b)^\top$. The first row of its eigenvector equation gives $S_{xx}+S_{xy}b=\lambda_1$. The larger root of $\det(S-\lambda I)=0$ is

$$ \label{eq:or-ols-lambda}
\lambda_1=\tfrac12\!\left(S_{xx}+S_{yy}+
\sqrt{(S_{xx}-S_{yy})^2+4S_{xy}^2}\right).
$$

Substitution gives \eqref{eq:or-ols-slope}. If $S_{xy}=0$, $S$ is diagonal and its largest eigenspace gives precisely the remaining cases above.
