Biometrics, 000 000 000

a likelihood function takes the form,

$$
L_1(\xi) = \prod_{i=1}^{n} \prod_{k=1}^{3} \left\{ \begin{aligned} & \left( \exp \left\{ -G_k \left[ \Lambda(l_i) \exp(\boldsymbol{\nu}_k^{\top} \boldsymbol{z}_{ki}) \right] \right\} \right. \\ & \qquad \left. - \exp \left\{ -G_k \left[ \Lambda(r_i) \exp(\boldsymbol{\nu}_k^{\top} \boldsymbol{z}_{ki}) \right] \right\} \right) p_{ik}(\boldsymbol{\theta}) \end{aligned} \right\}^{I(U_i=k)}
$$

Through the Laplace transformation, an alternative expression of $G_k(x)$ can be given by

$$
-\log \left\{ \int_{0}^{\infty} \exp(-x\mu) \phi(\mu | \tilde{r}_k) d\mu \right\},
$$

where $\phi(\mu | \tilde{r}_k)$ is a density function indexed by $\tilde{r}_k$. For example, letting $\phi(\mu | \tilde{r}_k)$ be the gamma density function with mean one and variance $\tilde{r}_k$, we can obtain $G_k(x) = \log(1 + \tilde{r}_k x)/\tilde{r}_k$, which is a logarithmic transformation, with $\tilde{r}_k > 0$, and $G_k(x) = x$ with $\tilde{r}_k = 0$. Taking this view of $G_k(\cdot)$, we can convert the transformation model assumed into a proportional hazards frailty model with frailty $\mu_{ik}$, rendering a likelihood of the form,

$$
L_2(\xi) = \prod_{i=1}^{n} \prod_{k=1}^{3} \left\{ \int \left[ \exp \left\{ -\Lambda(l_i) \exp(\boldsymbol{\nu}_k^{\top} \boldsymbol{z}_{ki}) \mu_{ik} \right\} \right. \right. \\ \left. \left. - \exp \left\{ -\Lambda(r_i) \exp(\boldsymbol{\nu}_k^{\top} \boldsymbol{z}_{ki}) \mu_{ik} \right\} \right] \phi(\mu_{ik} | \tilde{r}_k) d\mu_{ik} p_{ik}(\boldsymbol{\theta}) \right\}^{I(U_i=k)} . \quad (1)
$$

For the nuisance unknown function $\Lambda(\cdot)$, we assume it has nonnegative jump sizes at the distinct finite observation times, denoted by $c_1 < \dots < c_{q_n}$. Here, $q_n$ is determined by the data and has the same order as $n$. Denote the nonnegative jump sizes as $\{\lambda_1, \dots, \lambda_{q_n}\}$, and then we have $\Lambda(t) = \sum_{c_l \le t} \lambda_l$. In the sequel, $\xi$ contains $\boldsymbol{\lambda}_n = (\lambda_1, \dots, \lambda_{q_n})^{\top}$ instead of $\Lambda(\cdot)$, and the likelihood function (1) can be rewritten as

$$
L_3(\xi) = \prod_{i=1}^{n} \prod_{k=1}^{3} \left( \int \exp \left\{ -\sum_{c_l \le l_i} \lambda_l \exp(\boldsymbol{\nu}_k^{\top} \boldsymbol{z}_{ki}) \mu_{ik} \right\} \right. \\ \left. \left[ 1 - \exp \left\{ -\sum_{l_i < c_l \le r_i} \lambda_l \exp(\boldsymbol{\nu}_k^{\top} \boldsymbol{z}_{ki}) \mu_{ik} \right\} \right]^{I(r_i < \infty)} \phi(\mu_{ik} | \tilde{r}_k) d\mu_{ik} p_{ik}(\boldsymbol{\theta}) \right)^{I(U_i=k)} \quad (2)
$$

We further simplify the likelihood (2) by introducing three sets of independent Poisson variables $\{\tilde{Z}_{i11}, \dots, \tilde{Z}_{i1q_n}\}$, $\{\tilde{Z}_{i21}, \dots, \tilde{Z}_{i2q_n}\}$, and $\{\tilde{Z}_{i31}, \dots, \tilde{Z}_{i3q_n}\}$, with means $\{\lambda_l \exp(\boldsymbol{\nu}_1^{\top} \boldsymbol{z}_{1i}) \mu_{i1}; l = 1, \dots, q_n\}$, $\{\lambda_l \exp(\boldsymbol{\nu}_2^{\top} \boldsymbol{z}_{2i}) \mu_{i2}; l = 1, \dots, q_n\}$, and $\{\lambda_l \exp(\boldsymbol{\nu}_3^{\top} \boldsymbol{z}_{3i}) \mu_{i3}; l =$