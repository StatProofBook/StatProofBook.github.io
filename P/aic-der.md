---
layout: proof
mathjax: true

author: "apolmig with Codex (AI agent)"
affiliation: ""
e_mail: ""
date: 2026-11-30 01:42:00

title: "Derivation of the Akaike information criterion"
chapter: "Model Selection"
section: "Classical information criteria"
topic: "Akaike information criterion"
theorem: "Derivation"

sources:
  - authors: "Hirotugu Akaike"
    year: 1974
    title: "A new look at the statistical model identification"
    in: "IEEE Transactions on Automatic Control"
    pages: "vol. 19, no. 6, pp. 716-723"
    doi: "10.1109/TAC.1974.1100705"
    url: "https://doi.org/10.1109/TAC.1974.1100705"
  - authors: "Gerda Claeskens and Nils Lid Hjort"
    year: 2008
    title: "Akaike's information criterion"
    in: "Model Selection and Model Averaging"
    pages: "Sections 2.2-2.3, pp. 23-31"
    doi: "10.1017/CBO9780511790485.003"
    url: "https://doi.org/10.1017/CBO9780511790485.003"

proof_id: "P594"
shortcut: "aic-der"
username: "apolmig"
---


**Theorem:** Let $X$ and $Y$ be independent samples of $n$ independent observations from the same density $f_{\theta_0}$ in a model of fixed dimension $k$. Let $\ell_X(\theta)=\sum_i\ln f_\theta(X_i)$ be the [log-likelihood](/D/llf), $\hat{\theta}$ its [maximizer](/D/mle) and $q(\theta)=\mathrm{E}[\ln f_\theta(X_1)]$, with the expectation taken at $\theta_0$.

Suppose $\theta_0$ and the consistent fit $\hat{\theta}$ are interior. Assume common support, positive densities there, finite expected log-likelihoods and twice continuous differentiability along the segment from $\theta_0$ to $\hat{\theta}$. Assume both differentiations may pass under the integrals defining the normalization and $q$ near $\theta_0$, and the per-observation Fisher information $I=-\nabla^2 q(\theta_0)$ is finite and positive definite.

Assume the following moment conditions. Let $h=\sqrt{n}(\hat{\theta}-\theta_0)$, $\theta_t=\theta_0+th/\sqrt{n}$ and

$$ \label{eq:aic-bounds}
\begin{split}
J_X(t)&=-n^{-1}\nabla^2\ell_X(\theta_t),\quad J_q(t)=-\nabla^2 q(\theta_t),\\
B_n&=\sup_{0 \leq t \leq 1}\left(\lVert J_X(t)-I\rVert+\lVert J_q(t)-I\rVert\right) \; .
\end{split}
$$

Use the Euclidean vector norm and associated matrix norm. Assume $\mathrm{E}[\lVert h\rVert^4]=O(1)$ and $\mathrm{E}[B_n^4] \to 0$. Then the [Akaike information criterion](/D/aic) is asymptotically unbiased for expected [deviance](/D/dev) on the fresh sample,

$$ \label{eq:aic-der}
\mathrm{E}_X[-2\ell_X(\hat{\theta})+2k]
=\mathrm{E}_{X,Y}[-2\ell_Y(\hat{\theta})]+o(1) \; .
$$


**Proof:** Given $X$, the fit is fixed and the $Y_i$ are fresh draws. Thus, $\mathrm{E}[\ell_Y(\hat{\theta}) \vert X]=nq(\hat{\theta})$. We will compute the expected difference between $\ell_X(\hat{\theta})$ and $nq(\hat{\theta})$.

Write $s_\theta(x)=\nabla\ln f_\theta(x)$ and $H_\theta(x)=\nabla^2\ln f_\theta(x)$. Differentiating the normalization once gives

$$ \label{eq:aic-zero}
\begin{split}
0&=\nabla\int f_\theta(x)\,\mathrm{d}x
=\int\nabla f_\theta(x)\,\mathrm{d}x\\
&=\int f_\theta(x)s_\theta(x)\,\mathrm{d}x
=\mathrm{E}_\theta[s_\theta(X_1)] \; .
\end{split}
$$

Differentiating again, the product rule gives two terms,

$$ \label{eq:aic-info}
\begin{split}
0&=\int\nabla^2 f_\theta(x)\,\mathrm{d}x\\
&=\int\left[s_\theta(x)(\nabla f_\theta(x))^\mathrm{T}
+f_\theta(x)H_\theta(x)\right]\mathrm{d}x\\
&=\mathrm{E}_\theta\left[s_\theta(X_1)s_\theta(X_1)^\mathrm{T}+H_\theta(X_1)\right] \; .
\end{split}
$$

In $q$ the averaging law stays fixed at $\theta_0$. With $s=s_{\theta_0}$ and $Z=n^{-1/2}\sum_i s(X_i)$, these identities imply

$$ \label{eq:aic-information}
\begin{split}
\nabla q(\theta_0)&=\mathrm{E}[s(X_1)]=0,\\
-\nabla^2 q(\theta_0)&=-\mathrm{E}[H_{\theta_0}(X_1)]
=\mathrm{E}[s(X_1)s(X_1)^\mathrm{T}]=I,\\
\mathrm{E}[ZZ^\mathrm{T}]&=\frac1n\sum_{i,j}\mathrm{E}[s(X_i)s(X_j)^\mathrm{T}]
=\frac1n\sum_i I=I \; .
\end{split}
$$

The cross terms vanish by independence and the zero score mean. Integrating the score derivative along $\theta_t$ gives

$$ \label{eq:aic-score}
\begin{split}
0&=n^{-1/2}\nabla\ell_X(\hat{\theta})\\
&=Z+\int_0^1 n^{-1}\nabla^2\ell_X(\theta_t)h\,\mathrm{d}t\\
&=Z-Ih+r_s,\quad
r_s=\int_0^1[I-J_X(t)]h\,\mathrm{d}t \; .
\end{split}
$$

Thus, $\lVert r_s\rVert\leq B_n\lVert h\rVert$. Cauchy-Schwarz and the assumed fourth moments yield

$$ \label{eq:aic-score-bound}
\mathrm{E}\lVert r_s\rVert^2\leq
(\mathrm{E}B_n^4)^{1/2}(\mathrm{E}\lVert h\rVert^4)^{1/2}=o(1) \; .
$$

For the values of the two objectives, Taylor's integral remainder has weight $1-t$. Since $\int_0^1(1-t)\,\mathrm{d}t=1/2$, we obtain

$$ \label{eq:aic-quadratic}
\begin{split}
\ell_X(\hat{\theta})-\ell_X(\theta_0)
&= Z^\mathrm{T}h-\int_0^1(1-t)h^\mathrm{T}J_X(t)h\,\mathrm{d}t\\
&= Z^\mathrm{T}h-\tfrac12 h^\mathrm{T} I h+r_X,\\
nq(\hat{\theta})-nq(\theta_0)
&=\sqrt{n}\nabla q(\theta_0)^\mathrm{T}h
-\int_0^1(1-t)h^\mathrm{T}J_q(t)h\,\mathrm{d}t\\
&=-\tfrac12 h^\mathrm{T} I h+r_q \; .
\end{split}
$$

For $j=X,q$ we have $r_j=\int_0^1(1-t)h^\mathrm{T}[I-J_j(t)]h\,\mathrm{d}t$. Hence

$$ \label{eq:aic-mean-bound}
\begin{split}
\mathrm{E}[\lvert r_X\rvert+\lvert r_q\rvert]
&\leq\tfrac12\mathrm{E}[B_n\lVert h\rVert^2]\\
&\leq\tfrac12(\mathrm{E}B_n^2)^{1/2}(\mathrm{E}\lVert h\rVert^4)^{1/2}=o(1) \; .
\end{split}
$$

Subtract the two expansions. Their quadratic terms cancel and $\mathrm{E}[\ell_X(\theta_0)]=nq(\theta_0)$. Substituting $h=I^{-1}(Z+r_s)$ from $\eqref{eq:aic-score}$ gives

$$ \label{eq:aic-optimism}
\begin{split}
\mathrm{E}[\ell_X(\hat{\theta})-nq(\hat{\theta})]
&=\mathrm{E}[Z^\mathrm{T}h]+o(1)\\
&=\mathrm{tr}(I^{-1}\mathrm{E}[ZZ^\mathrm{T}])
+\mathrm{E}[Z^\mathrm{T}I^{-1}r_s]+o(1)\\
&=k+o(1) \; .
\end{split}
$$

Indeed the absolute cross term in expectation is bounded by $\lVert I^{-1}\rVert\sqrt{\mathrm{tr}(I)\,\mathrm{E}\lVert r_s\rVert^2}=o(1)$. Multiplying by $-2$ and using $\mathrm{E}[\ell_Y(\hat{\theta}) \vert X]=nq(\hat{\theta})$ gives $\eqref{eq:aic-der}$.

Normal example. Fit a single mean $\mu$ with known variance $\sigma^2$. The fit is $\bar{X}$, with variance $\sigma^2/n$. Since $\sum_i(X_i-\mu)=n(\bar{X}-\mu)$,

$$ \label{eq:aic-training}
\begin{split}
\sum_i(X_i-\bar{X})^2
&=\sum_i(X_i-\mu)^2-2(\bar{X}-\mu)\sum_i(X_i-\mu)+n(\bar{X}-\mu)^2\\
&=\sum_i(X_i-\mu)^2-n(\bar{X}-\mu)^2,\\
\mathrm{E}\left[\sum_i(X_i-\bar{X})^2\right]
&=n\sigma^2-n\sigma^2/n=(n-1)\sigma^2 \; .
\end{split}
$$

For a fresh sample, independence makes the expected cross product zero,

$$ \label{eq:aic-test}
\begin{split}
\mathrm{E}\left[\sum_i(Y_i-\bar{X})^2\right]
&=\sum_i\left[\mathrm{E}[(Y_i-\mu)^2]-2\mathrm{E}(Y_i-\mu)\mathrm{E}(\bar{X}-\mu)
+\mathrm{E}[(\bar{X}-\mu)^2]\right]\\
&=n(\sigma^2+\sigma^2/n)=(n+1)\sigma^2 \; .
\end{split}
$$

The common term $n\ln(2\pi\sigma^2)$ in the two deviances cancels. Their expected difference is exactly

$$ \label{eq:aic-normal}
\mathrm{E}[-2\ell_Y(\bar{X})+2\ell_X(\bar{X})]
=\frac{(n+1)\sigma^2-(n-1)\sigma^2}{\sigma^2}=2 \; .
$$
