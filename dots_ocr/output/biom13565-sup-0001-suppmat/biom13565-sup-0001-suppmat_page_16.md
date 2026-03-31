Biometrics, 000 000 000

# Web Appendix C: Additional Details About Numerical Studies

*Detailed data generation scheme for simulation studies*

We take the following steps to generate the simulated data:

*Step 1.* Generate $\mathbf{X} = (X_1, X_2)^\top$, where $X_1 \sim \text{Bernoulli}(0.5)$, and $X_2 \sim \text{Uniform}(0, 1)$.

*Step 2.* Generate the latent compliance class membership $U$ (i.e. always-taker, complier or never-taker) from model (3) with $\tilde{\mathbf{X}} = (1, X_1, X_2)^\top$, $\boldsymbol{\theta}_1 = (-0.5, 0.5, -1)^\top$, and $\boldsymbol{\theta}_3 = (0, -1, -0.5)^\top$. Under these specifications, the proportions of always-taker and complier are about 25% and 50%, respectively.

*Step 3.* Generate the IV, $A$, from the *Bernoulli(0.5)* distribution.

*Step 4.* Determine actual treatment $D$ by the values of $A$ and $U$.

*Step 5.* Generate $T$ from model (2) according to the value of $U$.

*Step 6.* Generate the observed interval-censored data by (i) generating a series of observation times from a homogeneous Poisson process with inter-observation times being independently and identically distributed as exponential with mean of 0.2 and setting the length of study to be 7; (ii) determining $(L, R]$ by contrasting $T$ with the generated observation times.

In Step 5, we use $G_k(x) = \log(1 + \tilde{r}_k x)/\tilde{r}_k$ with $\tilde{r}_k = 0$ or 1, which corresponds to the proportional hazards or proportional odds models, respectively. We set $\Lambda(t) = 0.5 \log(1+0.5t)$, and consider different covariate effects among the three compliance classes by letting $\boldsymbol{\nu}_1 = (\alpha_1, \boldsymbol{\gamma}_1^\top)^\top = (1, 1, -1)^\top$, $\boldsymbol{\nu}_2 = (\beta_2, \boldsymbol{\gamma}_2^\top)^\top = (0.5, 0.5, -0.5)^\top$, and $\boldsymbol{\nu}_3 = (\alpha_3, \boldsymbol{\gamma}_3^\top)^\top = (-0.1, 0.3, -0.3)^\top$.

*Additional simulations comparing the proposed method with the Mid-EM method*

We further examine another simulation setting, where $\Lambda(t) = \log(1 + t)$ but other configurations remain the same. In this setup, the average width of the generated intervals equals 3 and the length of follow-up equals 15. On average, we have about 6.1% and 24.5% right-censored observations in the complier group under the proportional hazards and proportional odds models, respectively. Simulation results presented in Web Table 1 suggest that the naive Mid-EM method can yield