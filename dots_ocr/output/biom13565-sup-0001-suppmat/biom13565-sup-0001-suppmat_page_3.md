Complier Causal Treatment Effect with Interval-Censored Data

$1, \dots, q_n\}$, respectively. Then the likelihood function (2) can be equivalently expressed as

$$
L_4(\boldsymbol{\xi}) = \prod_{i=1}^{n} \prod_{k=1}^{3} \left\{ \int P\left( \sum_{c_l \le l_i} \tilde{Z}_{ikl} = 0 \mid \mathbf{z}_{ki}, \mu_{ik} \right) P\left( \sum_{l_i < c_l \le r_i} \tilde{Z}_{ikl} > 0 \mid \mathbf{z}_{ki}, \mu_{ik} \right)^{I(r_i < \infty)} \right. \\ \left. \qquad \phi(\mu_{ik} \mid \tilde{r}_k) \mathrm{d}\mu_{ik} p_{ik}(\boldsymbol{\theta}) \right\}^{I(U_i=k)} . \quad (3)
$$

Let $p(\tilde{Z}_{ikl} | \lambda_l \exp(\nu_k^\top \mathbf{z}_{ki}) \mu_{ik})$ denote the probability mass function of $\tilde{Z}_{ikl}$ with the parameter, $\lambda_l \exp(\nu_k^\top \mathbf{z}_{ki}) \mu_{ik}$, for each $l$ and $k$. By treating all latent variables including $\mu_{ik}$'s and $\tilde{Z}_{ikl}$'s, and $U_i$'s as observable, we can get the following complete data likelihood function

$$
L_c(\boldsymbol{\xi}) = \prod_{i=1}^{n} \prod_{k=1}^{3} \prod_{l=1}^{q_n} \left\{ p(\tilde{Z}_{ikl} | \lambda_l \exp(\boldsymbol{\nu}_k^\top \mathbf{z}_{ki}) \mu_{ik}) \phi(\mu_{ik} | \tilde{r}_k) p_{ik}(\boldsymbol{\theta}) \right\}^{I(U_i=k)}, \quad (4)
$$

where $\sum_{c_l \le l_i} \tilde{Z}_{ikl} = 0$ and $\sum_{l_i < c_l \le r_i} \tilde{Z}_{ikl} > 0$ if $r_i < \infty$; $\sum_{c_l \le l_i} \tilde{Z}_{ikl} = 0$ if $r_i = \infty$, for $k = 1, 2, 3$. Note that by the above data augmentations, the form of complete data likelihood function (4) becomes much simpler than that of observed data likelihood function $L_0(\xi)$. Moreover, it is easy to show the concave property of (4). This feature would greatly facilitate the subsequent maximization procedure.

In the E-step of the algorithm, we take conditional expectations with respect to all latent variables in the $\log\{L_c(\xi)\}$. This yields

$$
Q(\boldsymbol{\xi} | \boldsymbol{\xi}^{(m)}) = Q_1(\boldsymbol{\nu}, \boldsymbol{\lambda}_n | \boldsymbol{\xi}^{(m)}) + Q_2(\boldsymbol{\theta} | \boldsymbol{\xi}^{(m)}), \quad (5)
$$

where $\boldsymbol{\xi}^{(m)}$ denotes the estimator of $\boldsymbol{\xi}$ at the $m$th iteration,

$$
Q_1(\boldsymbol{\nu}, \boldsymbol{\lambda}_n | \boldsymbol{\xi}^{(m)}) = \sum_{i=1}^{n} \sum_{k=1}^{3} \sum_{l=1}^{q_n} \left\{ \begin{aligned} & - \lambda_l \exp(\boldsymbol{\nu}_k^\top \mathbf{z}_{ki}) \mathrm{E}\{\mu_{ik} I(U_i = k)\} \\ & + \mathrm{E}\{\tilde{Z}_{ikl} I(U_i = k)\} \log(\lambda_l \exp(\boldsymbol{\nu}_k^\top \mathbf{z}_{ki})) \end{aligned} \right\},
$$

$$
Q_2(\boldsymbol{\theta} | \boldsymbol{\xi}^{(m)}) = \sum_{i=1}^{n} \sum_{k=1}^{3} \log(p_{ik}(\boldsymbol{\theta})) e_{ikd_i a_i},
$$

and $e_{ikd_ia_i} = \mathrm{E}\{I(U_i = k)\}$, for $i = 1, \dots, n$, $k = 1, 2, 3$. Here and hereafter, for notational simplicity, we ignore the conditional arguments in the conditional expectations. Through the expression of $Q(\boldsymbol{\xi} | \boldsymbol{\xi}^{(m)})$ in (5), we find that the parameters in the assumed semiparametric trans-