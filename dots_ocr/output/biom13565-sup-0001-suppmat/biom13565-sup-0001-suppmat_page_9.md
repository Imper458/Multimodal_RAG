Complier Causal Treatment Effect with Interval-Censored Data

$\boldsymbol{\nu}_2 = (\beta_2, \gamma_2^\top)^\top$, and $\boldsymbol{\nu}_3 = (\alpha_3, \gamma_3^\top)^\top$, $\boldsymbol{\theta} = (\theta_1^\top, \theta_3^\top)^\top$, $\boldsymbol{Z}_1 = (1, \boldsymbol{X}^\top)^\top$, $\boldsymbol{Z}_2 = (D, \boldsymbol{X}^\top)^\top$, and $\boldsymbol{Z}_3 = (1, \boldsymbol{X}^\top)^\top$.

To show the model identification, we proceed with the following three steps:

**Step 1:** by considering the case with $D = 1$ and $A = 0$, based on the identity (L.1) above, we have
$$ \exp(-G_k[\Lambda_*(t) \exp(\alpha_{1*} + \gamma_{1*}^\top \mathbf{X})]) p_1(\boldsymbol{\theta}_*) = \exp(-G_k[\Lambda_0(t) \exp(\alpha_{10} + \gamma_{10}^\top \mathbf{X})]) p_1(\boldsymbol{\theta}_0). $$ Given $p_1(\boldsymbol{\theta}_*)$ and $p_1(\boldsymbol{\theta}_0)$ are both logistic models, by the similar arguments in the proof of Theorem 1 of Li and Sy (2001), we can conclude $\boldsymbol{\theta}_{1*} = \boldsymbol{\theta}_{10}$ given $\boldsymbol{\theta}_{10} \neq 0$ and $\boldsymbol{\theta}_{30} \neq 0$ in condition (A5). Then we have $\Lambda_*(t) \exp(\alpha_{1*} + \gamma_{1*}^\top \mathbf{X}_1) = \Lambda_0(t) \exp(\alpha_{10} + \gamma_{10}^\top \mathbf{X}_1)$ since $\exp(\cdot)$ and $G_k(\cdot)$ are both known monotone functions. By taking the logarithm, we have $\log\{\Lambda_*(t) \exp(\alpha_{1*})\} + \gamma_{1*}^\top \mathbf{X}_1 = \log\{\Lambda_0(t) \exp(\alpha_{10})\} + \gamma_{10}^\top \mathbf{X}_1$. Using condition (A5), we can conclude that $\Lambda_*(t) \exp(\alpha_{1*}) = \Lambda_0(t) \exp(\alpha_{10})$ and $\gamma_{1*} = \gamma_{10}$.

**Step 2:** by considering $D = 0$ and $A = 1$ and using the similar arguments in Step 1, we have
$$ \Lambda_*(t) \exp(\alpha_{3*}) = \Lambda_0(t) \exp(\alpha_{30}), \quad \gamma_{3*} = \gamma_{30}, \quad \text{and} \quad \theta_{3*} = \theta_{30}. $$

**Step 3:** by considering the case with $D = A$ and using the results obtained above, we get
$$ \Lambda_*(t) \exp(\boldsymbol{\nu}_{2*}^\top \mathbf{Z}_2) = \Lambda_0(t) \exp(\boldsymbol{\nu}_{20}^\top \mathbf{Z}_2). $$ By taking the logarithm transformation on both sides, we have $\log\{\Lambda_*(t)\} + \boldsymbol{\nu}_{2*}^\top \mathbf{Z}_2 = \log\{\Lambda_0(t)\} + \boldsymbol{\nu}_{20}^\top \mathbf{Z}_2$. Using condition (A5), we can conclude that $\Lambda_*(t) = \Lambda_0(t)$, $\beta_{2*} = \beta_{20}$, and $\gamma_{2*} = \gamma_{20}$.

Finally, since we have proved $\Lambda_*(t) = \Lambda_0(t)$, $\Lambda_*(t) \exp(\alpha_{1*}) = \Lambda_0(t) \exp(\alpha_{10})$, and $\Lambda_*(t) \exp(\alpha_{3*}) = \Lambda_0(t) \exp(\alpha_{30})$ in Step 3, Step 1, and Step 2 respectively, we obtain $\alpha_{1*} = \alpha_{10}$ and $\alpha_{3*} = \alpha_{30}$. This completes the proof of Lemma 1.

**Proof of Theorem 1:**

We first show that $\limsup_n \hat{\Lambda}_n(\tau_u) < \infty$ with probability one. That is, $\hat{\Lambda}_n(t)$ can be regarded as a bounded measure. For this, define

$$
\tilde{\Lambda}(t) = \int_{0}^{t} \frac{\Lambda'_{0}(s)}{f_{1}(s)} d\left\{ \frac{1}{n} \sum_{i=1}^{n} \sum_{j=0}^{J_i} \Delta_j I(V_{ij} < s) \right\},
$$

where $f_1(t)$ denotes the Radon-Nikodym derivative of $E\{\sum_{j=0}^J \Delta_j I(V_j < t)\}$. We can conclude