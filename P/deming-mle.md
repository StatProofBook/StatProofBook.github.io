---
layout: proof
mathjax: true

author: "apolmig"
affiliation: ""
e_mail: ""
date: 2026-11-30 04:57:00

title: "Maximum likelihood estimation for Deming regression"
chapter: "Statistical Models"
section: "Univariate normal data"
topic: "Deming regression"
theorem: "Maximum likelihood estimation"

sources:
  - authors: "B. G. Francq and B. B. Govaerts"
    year: 2014
    title: "Hyperbolic confidence bands of errors-in-variables regression lines applied to method comparison studies"
    in: "Journal de la Société Française de Statistique"
    pages: "155(1), pp. 23–45, section 4.1.1"
    url: "https://www.numdam.org/item/JSFS_2014__155_1_23_0/"

proof_id: "P603"
shortcut: "deming-mle"
username: "apolmig"
---


**Theorem:** Suppose $n\geq2$ pairs $z_i=(x_i,y_i)^\mathrm{T}$ follow the [functional Deming model](/D/deming) with known variance ratio $\lambda>0$. As in [orthogonal regression](/P/orthreg-ols), write $\bar{z}=(\bar{x},\bar{y})^\mathrm{T}$ and

$$ \label{eq:deming-scatter}
S=\sum_{i=1}^{n}(z_i-\bar{z})(z_i-\bar{z})^\mathrm{T}
=\begin{pmatrix}s_x^2&c_{xy}\\c_{xy}&s_y^2\end{pmatrix}.
$$

With fixed error variance $\sigma^2>0$ and $c_{xy}\neq0$, the unique [maximum likelihood estimates](/D/mle) of slope, intercept and true inputs are

$$ \label{eq:deming-mle-line}
\begin{split}
\hat{b}&=\frac{s_y^2-\lambda s_x^2+
\sqrt{(s_y^2-\lambda s_x^2)^2+4\lambda c_{xy}^2}}{2c_{xy}},\\
\hat{a}&=\bar{y}-\hat{b}\bar{x},\qquad
\hat{\xi}_i=\frac{\lambda x_i+\hat{b}(y_i-\hat{a})}{\lambda+\hat{b}^2}.
\end{split}
$$

If $c_{xy}=0$, the minimizing slope is zero for $s_y^2\lt\lambda s_x^2$, and every finite slope minimizes for equality, with the corresponding intercept and inputs above. For $s_y^2>\lambda s_x^2$ and $c_{xy}=0$ there is no finite maximizing slope.

If $\sigma^2$ is unknown, a joint maximum exists exactly when a finite minimizing slope exists and its minimized weighted sum of squares $Q_{\min}$ is positive. In that case the same line and input estimates apply, with $\hat{\sigma}^2=Q_{\min}/(2n)$.


**Proof:** Put $s=\sigma^2$. Multiplying the $2n$ independent [normal densities](/P/norm-pdf) and taking logarithms gives

$$ \label{eq:deming-loglik}
\begin{split}
\ell&=-n\ln(2\pi s\sqrt{\lambda})-\frac{1}{2s}\sum_i Q_i(\xi_i),\\
Q_i(\xi)&=(x_i-\xi)^2+\frac{(y_i-a-b\xi)^2}{\lambda}.
\end{split}
$$

For fixed $a,b,s$, minimize each summand separately. Differentiating gives

$$ \label{eq:deming-input}
\begin{split}
Q_i^{\prime}(\xi)&=2(\xi-x_i)-\frac{2b}{\lambda}(y_i-a-b\xi),\\
Q_i^{\prime}(\xi)=0&\iff(\lambda+b^2)\xi=\lambda x_i+b(y_i-a),\\
\xi_i(a,b)&=\frac{\lambda x_i+b(y_i-a)}{\lambda+b^2}.
\end{split}
$$

The second derivative $2+2b^2/\lambda$ is positive. Put $r_i=y_i-a-bx_i$ and $D=\lambda+b^2$. At the fitted input the residuals and their weighted sum simplify to

$$ \label{eq:deming-cancel}
\begin{split}
x_i-\xi_i(a,b)&=\frac{Dx_i-\lambda x_i-b(y_i-a)}{D}=-\frac{br_i}{D},\\
y_i-a-b\xi_i(a,b)&=\frac{D(y_i-a)-b\lambda x_i-b^2(y_i-a)}{D}
=\frac{\lambda r_i}{D},\\
Q_i(\xi_i(a,b))&=\frac{b^2r_i^2}{D^2}+\frac{\lambda^2r_i^2}{\lambda D^2}
=\frac{r_i^2}{D}.
\end{split}
$$

At fixed $b$, the derivative with respect to the intercept is

$$ \label{eq:deming-intercept}
\begin{split}
\frac{\partial}{\partial a}\sum_i\frac{r_i^2}{D}
&=-\frac{2}{D}\sum_i(y_i-a-bx_i)
=-\frac{2n}{D}(\bar{y}-a-b\bar{x}).
\end{split}
$$

It vanishes at $a(b)=\bar{y}-b\bar{x}$, the unique minimum since $2n/D>0$. Thus the remaining criterion is

$$ \label{eq:deming-profile}
\begin{split}
Q(b)&=\frac{\sum_i[(y_i-\bar{y})-b(x_i-\bar{x})]^2}{\lambda+b^2}\\
&=\frac{s_y^2-2bc_{xy}+b^2s_x^2}{\lambda+b^2}.
\end{split}
$$

The quotient rule yields

$$ \label{eq:deming-quotient}
\begin{split}
\frac{D^2}{2}Q^{\prime}(b)
&=(bs_x^2-c_{xy})(\lambda+b^2)-b(s_y^2-2bc_{xy}+b^2s_x^2)\\
&=\lambda bs_x^2-\lambda c_{xy}+b^3s_x^2-b^2c_{xy}\\
&\quad-bs_y^2+2b^2c_{xy}-b^3s_x^2\\
&=c_{xy}b^2+(\lambda s_x^2-s_y^2)b-\lambda c_{xy}.
\end{split}
$$

For $c_{xy}\neq0$ the two roots have product $-\lambda$. At any fixed magnitude $t>0$, the term $-2bc_{xy}$ makes the sign of $c_{xy}$ preferable. Along $b=t\,\mathrm{sign}(c_{xy})$, the derivative with respect to $t$ has the sign of

$$ \label{eq:deming-sign}
\lvert c_{xy}\rvert t^2+(\lambda s_x^2-s_y^2)t-\lambda\lvert c_{xy}\rvert .
$$

This polynomial is negative at zero and positive beyond its unique positive root. Hence the root of $\eqref{eq:deming-quotient}$ with the sign of $c_{xy}$ is the unique global minimum. The quadratic formula gives $\eqref{eq:deming-mle-line}$.

If $c_{xy}=0$, then

$$ \label{eq:deming-degenerate}
Q(b)=s_x^2+\frac{s_y^2-\lambda s_x^2}{\lambda+b^2}.
$$

A negative numerator gives the minimum at $b=0$, and zero makes the criterion constant. For a positive numerator $Q(b)>s_x^2$ at every finite $b$, with limit $s_x^2$ as $\lvert b\rvert\to\infty$. The lines through the centroid approach $x=\bar{x}$. That vertical line is outside the finite-slope model, so the infimum is unattained.

When $\lambda=1$, $r_i^2/(1+b^2)$ is exactly the squared perpendicular distance from $z_i$ to the line. This recovers the [orthogonal fit](/P/orthreg-ols) whenever it has finite slope.

Finally, if a finite minimum exists, substitute it into $\eqref{eq:deming-loglik}$ and differentiate with respect to the variance $s$,

$$ \label{eq:deming-scale}
\begin{split}
\ell_{\mathrm{prof}}(s)&=-n\ln(2\pi s\sqrt{\lambda})-\frac{Q_{\min}}{2s},\\
\frac{\mathrm{d}\ell_{\mathrm{prof}}}{\mathrm{d}s}
&=-\frac ns+\frac{Q_{\min}}{2s^2}
=\frac{Q_{\min}-2ns}{2s^2}.
\end{split}
$$

For $Q_{\min}>0$ the derivative changes from positive to negative at $s=Q_{\min}/(2n)$. If $Q_{\min}=0$, the likelihood is unbounded as $s\downarrow0$. If no finite minimizing slope exists, every finite fit can be improved at its own fixed scale, precluding a joint maximum.
