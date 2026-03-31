Complier Causal Treatment Effect with Interval-Censored Data

We define

$$
Q_k(l, r; \mathbf{Z}_k, \boldsymbol{\nu}_k, \Lambda) = \exp \left( -G_k \left[ \Lambda(l) \exp(\boldsymbol{\nu}_k^\top \mathbf{Z}_k) \right] \right) - \exp \left( -G_k \left[ \Lambda(r) \exp(\boldsymbol{\nu}_k^\top \mathbf{Z}_k) \right] \right),
$$

and

$$
B_k(v, l, r; D, A, \mathbf{Z}, \boldsymbol{\eta}, \Lambda) = \frac{\exp(-G[\Lambda(v) \exp(\boldsymbol{\nu}_k^\top \mathbf{Z}_k)]) G'[\Lambda(v) \exp(\boldsymbol{\nu}_k^\top \mathbf{Z}_k)]}{\sum_{k \in \mathcal{K}_{D,A}} Q_k(l, r; \mathbf{Z}_k, \boldsymbol{\nu}_k, \Lambda) p_k(\boldsymbol{\theta})},
$$

where $\mathbf{Z} = (\mathbf{Z}_1^\top, \mathbf{Z}_2^\top, \mathbf{Z}_3^\top)^\top$.

For each $k$, the score function for $\nu_k$ denoted by $S_{\nu_k}(\eta, \Lambda)$ is

$$
S_{\nu_k}(\boldsymbol{\eta}, \Lambda) = \frac{\partial l(\boldsymbol{\eta}, \Lambda)}{\partial \boldsymbol{\nu}_k} = \sum_{j=0}^{J} \Delta_j \left\{ -B_k(V_j, V_{j+1}; D, A, \mathbf{Z}, \boldsymbol{\eta}, \Lambda) \Lambda(V_j) \exp(\boldsymbol{\nu}_k^\top \mathbf{Z}_k) \mathbf{Z}_k \right. \\
\left. \qquad + B_k(V_{j+1}, V_j, V_{j+1}; D, A, \mathbf{Z}, \boldsymbol{\eta}, \Lambda) \Lambda(V_{j+1}) \exp(\boldsymbol{\nu}_k^\top \mathbf{Z}_k) \mathbf{Z}_k \right\} p_k(\boldsymbol{\theta}).
$$

The score function for $\boldsymbol{\theta}_1$ denoted by $S_{\boldsymbol{\theta}_1}(\boldsymbol{\eta}, \Lambda)$ is

$$
S_{\boldsymbol{\theta}_1}(\boldsymbol{\eta}, \Lambda) = \frac{\partial l(\boldsymbol{\eta}, \Lambda)}{\partial \boldsymbol{\theta}_1} = \sum_{j=0}^{J} \Delta_j \frac{\sum_{k \in \mathcal{K}_{D,A}} Q_k(V_j, V_{j+1}; \mathbf{Z}_k, \boldsymbol{\nu}_k, \Lambda) \partial p_k(\boldsymbol{\theta}) / \partial \boldsymbol{\theta}_1}{\sum_{k \in \mathcal{K}_{D,A}} Q_k(V_j, V_{j+1}; \mathbf{Z}_k, \boldsymbol{\nu}_k, \Lambda) p_k(\boldsymbol{\theta})},
$$

and the score function for $\boldsymbol{\theta}_3$ denoted by $S_{\boldsymbol{\theta}_3}(\boldsymbol{\eta}, \Lambda)$ is

$$
S_{\boldsymbol{\theta}_3}(\boldsymbol{\eta}, \Lambda) = \frac{\partial l(\boldsymbol{\eta}, \Lambda)}{\partial \boldsymbol{\theta}_3} = \sum_{j=0}^{J} \Delta_j \frac{\sum_{k \in \mathcal{K}_{D,A}} Q_k(V_j, V_{j+1}; \mathbf{Z}_k, \boldsymbol{\nu}_k, \Lambda) \partial p_k(\boldsymbol{\theta}) / \partial \boldsymbol{\theta}_3}{\sum_{k \in \mathcal{K}_{D,A}} Q_k(V_j, V_{j+1}; \mathbf{Z}_k, \boldsymbol{\nu}_k, \Lambda) p_k(\boldsymbol{\theta})}.
$$

Let $h(t)$ be a nonnegative and nondecreasing function on $[\tau_l, \tau_u]$. We consider parametric submodel $\Lambda_\epsilon(t) = \Lambda(t) + \epsilon h(t)$. The score function for $\Lambda$ along this submodel is given by

$$
S_{\Lambda}(\boldsymbol{\eta}, \Lambda)[h] = \left. \frac{\partial l(\boldsymbol{\eta}, \Lambda_{\epsilon})}{\partial \epsilon} \right|_{\epsilon=0} = \sum_{j=0}^{J} \Delta_j \sum_{k \in \mathcal{K}_{D,A}} \left\{ \begin{array}{l} -B_k(V_j, V_{j+1}; D, A, \mathbf{Z}, \boldsymbol{\eta}, \Lambda) \exp(\boldsymbol{\nu}_k^{\top} \mathbf{Z}_k) h(V_j) \\ \\ + B_k(V_{j+1}, V_j, V_{j+1}; D, A, \mathbf{Z}, \boldsymbol{\eta}, \Lambda) \exp(\boldsymbol{\nu}_k^{\top} \mathbf{Z}_k) h(V_{j+1}) \end{array} \right\} p_k(\boldsymbol{\theta}).
$$

The efficient score for $\boldsymbol{\eta}$ at $(\boldsymbol{\eta}_0, \Lambda_0)$ is $\tilde{l}(\boldsymbol{\eta}_0, \Lambda_0) = S_{\boldsymbol{\eta}}(\boldsymbol{\eta}_0, \Lambda_0) - S_{\Lambda}(\boldsymbol{\eta}_0, \Lambda_0)[h^*]$, where $S_{\boldsymbol{\eta}}(\boldsymbol{\eta}_0, \Lambda_0) =$
$(S_{\nu_1}(\boldsymbol{\eta}_0, \Lambda_0)^{\top}, S_{\nu_2}(\boldsymbol{\eta}_0, \Lambda_0)^{\top}, S_{\nu_3}(\boldsymbol{\eta}_0, \Lambda_0)^{\top}, S_{\theta_1}(\boldsymbol{\eta}_0, \Lambda_0)^{\top}, S_{\theta_3}(\boldsymbol{\eta}_0, \Lambda_0)^{\top})^{\top}$, $h^*$ is a $s$-dimensional