Complier Causal Treatment Effect with Interval-Censored Data

$\frac{\exp(\theta_k^\top \tilde{x}_i)}{1+\exp(\theta_1^\top \tilde{x}_i)+\exp(\theta_3^\top \tilde{x}_i)}$, for $i = 1, \dots, n$, and $k = 1, 2, 3$. Furthermore, we propose to employ Gauss-Laguerre quadrature technique to calculate the following item that has no closed form,

$$
\int \frac{\mu_{ik}(\exp\{-\mu_{ik}W_{1ik}\} - \exp\{-\mu_{ik}W_{2ik}\})}{1 - \exp\{-\mu_{ik}(W_{2ik} - W_{1ik})\}} \phi(\mu_{ik} | \tilde{r}_k) d\mu_{ik}.
$$

In the M-step, by setting $\partial Q_1(\nu, \lambda_n | \xi^{(m)}) / \partial \lambda_l = 0$, we can update $\lambda_l$ with the following closed-form expression,

$$
\lambda_l = \frac{\sum_{i=1}^{n} \sum_{k=1}^{3} \mathrm{E}\{\tilde{Z}_{ikl} I(U_i = k)\}}{\sum_{i=1}^{n} \sum_{k=1}^{3} \exp(\nu_k^\top z_{ki}) \mathrm{E}\{\mu_{ik} I(U_i = k)\}}, \quad l = 1, \dots, q_n. \quad (10)
$$

As mentioned earlier, $q_n$ has the same order as sample size $n$. By introducing three sets of latent Poisson variables in the data augmentation procedure, we obtain closed-form solutions for the high dimensional parameter, $\lambda_n$, thereby greatly simplifying the computation and thus makes the optimization procedure easy to implement. This is another important advantage of the proposed EM algorithm.

To estimate $\nu_k$ ($k = 1, 2, 3$), we use the score equation given by

$$
\sum_{i=1}^{n} \sum_{l=1}^{q_n} \left[ -\lambda_l \mathrm{E}\{\mu_{ik} I(U_i = k)\} \exp(\nu_k^\top z_{ki}) + \mathrm{E}\{\tilde{Z}_{ikl} I(U_i = k)\} \right] z_{ki} = 0. \quad (11)
$$

To estimate $\theta_k$ ($k = 1, 3$), we obtain the score equation by letting $\partial Q_2(\theta | \xi^{(m)}) / \partial \theta_k = 0$. This leads to

$$
\sum_{i=1}^{n} \left\{ e_{ikd_i a_i} - \frac{\exp(\theta_k^\top \tilde{x}_i)}{1 + \exp(\theta_1^\top \tilde{x}_i) + \exp(\theta_3^\top \tilde{x}_i)} \right\} \tilde{x}_i = 0. \quad (12)
$$

Finally, the proposed EM algorithm is summarized as follows.

**Step 0.** Choose an initial value $\xi^{(0)}$.

**Step 1.** At the $(m+1)$th iteration, first calculate the conditional expectations $\mathrm{E}\{\tilde{Z}_{ikl} I(U_i = k)\}$, $\mathrm{E}\{\mu_{ik} I(U_i = k)\}$, and $e_{ikd_i a_i}$ at $\xi = \xi^{(m)}$, for $i = 1, \dots, n$, and $k = 1, 2, 3$.

**Step 2.** For $l = 1, \dots, q_n$, update $\lambda_l^{(m+1)}$ with the closed-form expression (10).

**Step 3.** Determine the updated $\nu_k^{(m+1)}$ from the score equation (11), for $k = 1, 2$, and $3$. This can be achieved via one step Newton-Raphson method after plugging the estimators of $\lambda_l$'s into the equation.