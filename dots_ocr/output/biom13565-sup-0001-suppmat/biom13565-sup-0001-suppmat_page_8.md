Biometrics, 000 000 000

$$
l(\boldsymbol{\eta}, \Lambda) = \sum_{j=0}^{J} \Delta_j \log \left\{ \sum_{k \in \mathcal{K}_{D,A}} \left[ \exp(-G_k[\Lambda(V_j) \exp(\boldsymbol{\nu}_k^{\top} \mathbf{Z}_k)]) \right. \right. \\ \left. \left. - \exp(-G_k[\Lambda(V_{j+1}) \exp(\boldsymbol{\nu}_k^{\top} \mathbf{Z}_k)]) \right] p_k(\boldsymbol{\theta}) \right\}
$$

where $\Delta_j = I(V_j < T \le V_{j+1})$, $\mathcal{K}_{D,A}$ is a set containing all possible $k$ determined by $D$ and $A$, and

$$
p_k(\boldsymbol{\theta}) = \frac{\exp(\boldsymbol{\theta}_k^{\top} \widetilde{\mathbf{X}})}{1 + \exp(\boldsymbol{\theta}_1^{\top} \widetilde{\mathbf{X}}) + \exp(\boldsymbol{\theta}_3^{\top} \widetilde{\mathbf{X}})}.
$$

**LEMMA 1:** If there exist two different sets of parameters $(\eta_*, \Lambda_*)$ and $(\eta_0, \Lambda_0)$ that yield $l(\eta_*, \Lambda_*) = l(\eta_0, \Lambda_0)$, then we have $\eta_* = \eta_0$ and $\Lambda_* = \Lambda_0$. That is, the parameters in the assumed models are identifiable.

**Proof of lemma 1:**

First, assume that there exist two different sets of parameters $(\eta_*, \Lambda_*)$ and $(\eta_0, \Lambda_0)$ that yield $l(\eta_*, \Lambda_*) = l(\eta_0, \Lambda_0)$. By setting $\Delta_j = 1$ for $j = j', \dots, J$ in $l(\eta_*, \Lambda_*) = l(\eta_0, \Lambda_0)$ and taking the sum of the resulting equations, we first have

$$
\sum_{k \in \mathcal{K}_{D,A}} \exp(-G_k[\Lambda_*(V_{j'}) \exp(\boldsymbol{\nu}_{k*}^{\top} \mathbf{Z}_k)]) p_k(\boldsymbol{\theta}_*) \\ = \sum_{k \in \mathcal{K}_{D,A}} \exp(-G_k[\Lambda_0(V_{j'}) \exp(\boldsymbol{\nu}_{k0}^{\top} \mathbf{Z}_k)]) p_k(\boldsymbol{\theta}_0).
$$

In the above equation, we can replace $V_{j'}$ by any $t$ that is smaller than or equal to $\tau_u$, since $j'$ is arbitrary. Then we have

$$
\sum_{k \in \mathcal{K}_{D,A}} \exp(-G_k[\Lambda_*(t) \exp(\boldsymbol{\nu}_{k*}^{\top} \mathbf{Z}_k)]) p_k(\boldsymbol{\theta}_*) = \sum_{k \in \mathcal{K}_{D,A}} \exp(-G_k[\Lambda_0(t) \exp(\boldsymbol{\nu}_{k0}^{\top} \mathbf{Z}_k)]) p_k(\boldsymbol{\theta}_0). \quad (L.1)
$$

In the above, $\mathcal{K}_{D,A} = \{1\}$ if $D=1$ and $A=0$, $\mathcal{K}_{D,A} = \{3\}$ if $D=0$ and $A=1$, $\mathcal{K}_{D,A} = \{1, 2\}$ if $D=A=1$, and $\mathcal{K}_{D,A} = \{2, 3\}$ if $D=A=0$. Here $\boldsymbol{\nu} = (\boldsymbol{\nu}_1^\top, \boldsymbol{\nu}_2^\top, \boldsymbol{\nu}_3^\top)^\top$, $\boldsymbol{\nu}_1 = (\alpha_1, \gamma_1^\top)^\top$,