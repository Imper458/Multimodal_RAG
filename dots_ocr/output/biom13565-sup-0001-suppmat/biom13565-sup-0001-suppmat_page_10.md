Biometrics, 000 000 000

that $\tilde{\Lambda}(t)$ converges uniformly to $\Lambda_0(t)$ with probability one for $t \in [\tau_l, \tau_u]$ because
$$ \frac{1}{n} \sum_{i=1}^n \sum_{j=0}^{J_i} \Delta_j I(V_{ij} < s) \rightarrow E\{\sum_{j=0}^J \Delta_j I(V_j < t)\} \text{ uniformly in } t \text{ with probability one as } n \rightarrow \infty. $$

Let $BV[\tau_l, \tau_u]$ denote the functions whose total variation in $[\tau_l, \tau_u]$ are bounded by a given constant. By conditions (A1) and (A2), we know that the class of functions

$$
\mathcal{F}_k = \{ \Lambda(t) \exp(\boldsymbol{\nu}_k^\top \mathbf{Z}_k) : \boldsymbol{\nu}_k \in \mathcal{E}_k, \Lambda \in BV[\tau_l, \tau_u] \}
$$

is a Donsker class due to the fact that $\mathcal{F}_k$ is a convex hull of functions $\{\exp(\boldsymbol{\nu}_k^\top \mathbf{Z}_k)\}$. In addition, the class of functions $\{\exp(\boldsymbol{\theta}_k^\top \tilde{\mathbf{X}}) : \boldsymbol{\theta}_k \in \mathcal{B}_k\}$ is also Donsker class for each $k$. Also note that

$$
\exp(-G_k[\Lambda(V_j) \exp(\boldsymbol{\nu}_k^\top \mathbf{Z}_k)]) - \exp(-G_k[\Lambda(V_{j+1}) \exp(\boldsymbol{\nu}_k^\top \mathbf{Z}_k)])
$$

is bounded away from zero. Then, the preservation of the Donsker property under the summation, product and quotient, as given in Examples 2.10.7-2.10.9 of van der Vaart and Wellner (1996), gives that $l(\eta_0, \tilde{\Lambda})$ belongs to some Donsker class. Then we can conclude that $|\mathbb{P}_n l(\eta_0, \tilde{\Lambda}) - \mathbb{P}l(\eta_0, \tilde{\Lambda})|$ converges almost surely to 0 as $n \to \infty$.

Since $(\hat{\eta}_n, \hat{\Lambda}_n)$ is the maximum likelihood estimator, we have $\mathbb{P}_n l(\hat{\eta}_n, \hat{\Lambda}_n) > \mathbb{P}_n l(\eta_0, \tilde{\Lambda})$. By the definition of $\tilde{\Lambda}$, we know that $\mathbb{P}l(\eta_0, \tilde{\Lambda})$ converges to $\mathbb{P}l(\eta_0, \Lambda_0)$, which is finite. Therefore, we can conclude that $\liminf_n \mathbb{P}_n l(\hat{\eta}_n, \hat{\Lambda}_n) \ge O(1)$.

Let $K$ be a sufficient large positive number that may vary from place to place below. Let $a$ be a positive number such that $\exp(\boldsymbol{\nu}_k^\top \mathbf{Z}_k) \ge a$ for all possible $\boldsymbol{\nu}_k$ and each $k$. Using condition (A3)