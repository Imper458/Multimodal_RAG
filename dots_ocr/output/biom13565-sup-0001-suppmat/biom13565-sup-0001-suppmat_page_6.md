Biometrics, 000 000 000

**Step 4.** For $k = 1, 3$, update $\theta_k^{(m+1)}$ by solving (12) with one step Newton-Raphson method.

**Step 5.** Repeat Steps 1 – 4 until the convergence is satisfied.

**Web Appendix B: Proofs of Theorems 1–3**

To establish the asymptotic properties of $\hat{\xi}_n$ given in Theorems 1, 2, and 3, we assume the following regularity conditions:

(A1) The true value $\eta_0$ belongs to a known compact set in $R^s$, where $s$ is the length of $\eta_0$, and $\Lambda_0(\cdot)$ is continuously differentiable with positive derivatives in $[\tau_l, \tau_u]$, where $[\tau_l, \tau_u]$ denotes the union of the supports of observation times.

(A2) The covariate vectors $\mathbf{X}$ and $\tilde{\mathbf{X}}$ are bounded with probability one.

(A3) The number of monitoring times, $J$, and has finite expectation. The conditional probability $P(V_J = \tau_u | J, \mathbf{X}, U)$ is greater than some positive constant. In addition, $P(V_{j+1} - V_j \ge \zeta | J, \mathbf{X}, U) = 1, j = 1, \dots, J$ for some positive constant $\zeta$.

(A4) The transformation function $G_k(\cdot)$ is twice continuously differentiable on $[0, \infty)$, with $G_k(0) = 0$, $G'_k(x) > 0$, and $G_k(\infty) = \infty$, where $G'_k(x) = dG_k(x)/dx$. In addition, there exists a positive constant $\rho_0$ such that

$$
\limsup_{x \to \infty} (1+x)^{\rho_0} \exp\{-G_k(x)\} < \infty.
$$

(A5) If $\phi(t) + \mathbf{X}^\top\boldsymbol{\vartheta} = 0$ for all $t \in [\tau_l, \tau_u]$ with probability one, then $\phi(t) = 0$ for $t \in [\tau_l, \tau_u]$ and $\boldsymbol{\vartheta} = 0$; In addition, $\beta_k = 0$ for $k = 1$ and $3$, $\alpha_2 = 0$, $\boldsymbol{\theta}_1 \neq 0$, and $\boldsymbol{\theta}_3 \neq 0$.

(A6) There exist $t_1^*, t_2^* \in [\tau_l, \tau_u]$, given which there are $s+2$ values of $(\mathbf{z}_1^\top, \mathbf{z}_2^\top, \mathbf{z}_3^\top, d, a, \tilde{\mathbf{x}}^\top)$ such that if

$$
\left( \kappa^\top \frac{\partial}{\partial \eta} + u_1 \frac{\partial}{\partial y_1} + u_2 \frac{\partial}{\partial y_2} \right) \Big|_{(\eta, y_1, y_2) = (\eta_0, \Lambda_0(t_1^*), \Lambda_0(t_2^*))} \\ \log \left\{ \sum_{k \in \mathcal{K}_{d,a}} \left( \exp\{-G_k[y_1 \exp(\nu_k^\top \mathbf{z}_k)]\} - \exp\{-G_k[y_2 \exp(\nu_k^\top \mathbf{z}_k)]\} \right) p_k(\boldsymbol{\theta}) \right\} = 0.
$$