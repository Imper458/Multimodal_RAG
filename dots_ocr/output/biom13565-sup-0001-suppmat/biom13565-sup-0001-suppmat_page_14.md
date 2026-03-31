Biometrics, 000 000 000

vector function satisfying

$$
\mathbb{P} \left[ \left( S_{\eta}(\boldsymbol{\eta}_0, \Lambda_0) - S_{\Lambda}(\boldsymbol{\eta}_0, \Lambda_0)[h^*] \right)^{\top} \left( S_{\Lambda}(\boldsymbol{\eta}_0, \Lambda_0)[h] \right) \right] = 0,
$$

for any $h$. By following the similar arguments given in Wen and Chen (2013) and Zeng et al.
(2017), we can show the existence of $h^*$ in the above equation.

The efficient Fisher information matrix for $\boldsymbol{\eta}$ at $(\boldsymbol{\eta}_0, \Lambda_0)$ is defined as $\mathbb{P}(\tilde{l}(\boldsymbol{\eta}_0, \Lambda_0)\tilde{l}(\boldsymbol{\eta}_0, \Lambda_0)^\top)$. We now verify that $\mathbb{P}(\tilde{l}(\boldsymbol{\eta}_0, \Lambda_0)\tilde{l}(\boldsymbol{\eta}_0, \Lambda_0)^\top)$ is positive definite or invertible. If this matrix is singular, there exists a nonzero vector $\boldsymbol{\kappa} \in \mathbb{R}^s$ such that $\boldsymbol{\kappa}^\top \mathbb{P}(\tilde{l}(\boldsymbol{\eta}_0, \Lambda_0)\tilde{l}(\boldsymbol{\eta}_0, \Lambda_0)^\top) \boldsymbol{\kappa} = 0$. It follows that, with probability one, $\boldsymbol{\kappa}^\top \tilde{l}(\boldsymbol{\eta}_0, \Lambda_0) = 0$. In other words, the score function along the submodel $\{\boldsymbol{\eta}_0 + \epsilon\boldsymbol{\kappa}, \Lambda_0 + \epsilon\boldsymbol{\kappa}^\top h^*\}$ is zero. Therefore,

$$
\sum_{j=0}^{J} \Delta_j \kappa^{\top} \left. \left( \frac{\partial}{\partial \eta} - h^* \frac{\partial}{\partial y_{1j}} - h^* \frac{\partial}{\partial y_{2j}} \right) \right|_{(\eta, y_{1j}, y_{2j})=(\eta_0, \Lambda_0(V_j), \Lambda_0(V_{j+1}))} \\
\log \left\{ \sum_{k \in \mathcal{K}_{D,A}} \left( \exp \left\{ -G_k [y_{1j} \exp(\boldsymbol{\nu}_k^\top \mathbf{Z}_k)] \right\} - \exp \left\{ -G_k [y_{2j} \exp(\boldsymbol{\nu}_k^\top \mathbf{Z}_k)] \right\} \right) \right) p_k(\boldsymbol{\theta}) \right\} = 0.
$$

Using the condition (A6), we know that $\boldsymbol{\kappa} = 0$, which results in a contradiction. Therefore, we can conclude that $\boldsymbol{\kappa}^\top \mathbb{P}(\tilde{l}(\boldsymbol{\eta}_0, \Lambda_0)\tilde{l}(\boldsymbol{\eta}_0, \Lambda_0)^\top)\boldsymbol{\kappa} = 0$ implies $\boldsymbol{\kappa} = 0$. That is, the efficient Fisher information matrix is invertible.

Using Taylor expansion, we can obtain

$$
\begin{align*}
\mathbb{P}\tilde{l}(\boldsymbol{\eta}_0, \Lambda) &= \mathbb{P}\tilde{l}(\boldsymbol{\eta}_0, \Lambda_0) + \mathbb{P}\{S_{\eta\Lambda}(\boldsymbol{\xi}_0)[\Lambda - \Lambda_0] - S_{\Lambda\Lambda}(\boldsymbol{\xi}_0)[h^*, \Lambda - \Lambda_0]\} \\
&\quad + O_p (\|\Lambda - \Lambda_0\|^2),
\end{align*}
$$

where $S_{\eta\Lambda}(\xi_0)[\Lambda - \Lambda_0]$ and $S_{\Lambda\Lambda}(\xi_0)[h^*, \Lambda - \Lambda_0]$ denote the derivative of $S_{\eta}(\xi_0)$ and $S_{\Lambda}(\xi_0)[h^*]$ along the submodel $\Lambda + \epsilon(\Lambda - \Lambda_0)$, respectively. Using the facts that $\mathbb{P}(S_{\eta}(\xi)S_{\Lambda}(\xi)[h]) = -\mathbb{P}(S_{\eta\Lambda}(\xi)[h])$, $\mathbb{P}(S_{\Lambda}(\xi)[h]S_{\Lambda}(\xi)[h]) = -\mathbb{P}(S_{\Lambda\Lambda}(\xi)[h, h])$, and by the consistency and the convergence rate of $\hat{\Lambda}_n$, we can conclude that

$$
\mathbb{P}\tilde{l}(\eta_0, \hat{\Lambda}_n) = \mathbb{P}\tilde{l}(\eta_0, \Lambda_0) - \mathbb{P}\{(S_{\eta}(\xi_0) - S_{\Lambda}(\xi_0)[h^*])S_{\Lambda}(\xi_0)[\Lambda - \Lambda_0]\} + O_p(\|\Lambda - \Lambda_0\|^2)
$$