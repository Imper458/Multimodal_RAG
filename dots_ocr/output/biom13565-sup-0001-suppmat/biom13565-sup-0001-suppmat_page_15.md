Complier Causal Treatment Effect with Interval-Censored Data

$$
= \mathbb{P}\tilde{l}(\boldsymbol{\eta}_0, \Lambda_0) - \mathbb{P}\{\tilde{l}(\boldsymbol{\eta}_0, \Lambda_0)S_{\Lambda}(\boldsymbol{\xi}_0)[\Lambda - \Lambda_0]\} + O_p(\|\Lambda - \Lambda_0\|^2) = O_p(n^{-2/3}),
$$

which implies $\sqrt{n}\mathbb{P}\tilde{l}(\boldsymbol{\eta}_0, \hat{\Lambda}_n) = o_p(1)$ since $\mathbb{P}\tilde{l}(\boldsymbol{\eta}_0, \Lambda_0) = 0$. We know from Example 19.11 of van der Vaart (1998) that the class of uniformly bounded functions with bounded variations is a Donsker class. By using Theorem 2.10.6 of van der Vaart and Wellner (1996), we can verify that $\tilde{l}(\boldsymbol{\eta}, \Lambda)$ is a uniformly bounded Donsker class. In addition, we have proved that $\hat{\boldsymbol{\xi}}_n$ is consistency.

Therefore, $\sqrt{n}(\mathbb{P}_n - \mathbb{P})(\tilde{l}(\hat{\boldsymbol{\eta}}_n, \hat{\Lambda}_n) - \tilde{l}(\boldsymbol{\eta}_0, \Lambda_0)) = o_p(1)$. Due to the fact that $\mathbb{P}_n\tilde{l}(\hat{\boldsymbol{\xi}}_n) = \mathbb{P}\tilde{l}(\boldsymbol{\xi}_0) = 0$ and $\mathbb{P}\tilde{l}(\boldsymbol{\xi}_0, \hat{\Lambda}_n) = o_p(1)$, we can have

$$
-\sqrt{n}\mathbb{P}(\tilde{l}(\hat{\boldsymbol{\xi}}_n) - \tilde{l}(\boldsymbol{\eta}_0, \hat{\Lambda}_n)) = \sqrt{n}\mathbb{P}_n\tilde{l}(\boldsymbol{\xi}_0) + o_p(1).
$$

By the mean value theorem, we have

$$
-\sqrt{n}\mathbb{P}\frac{\partial}{\partial\boldsymbol{\eta}}\tilde{l}(\boldsymbol{\eta}', \hat{\Lambda}_n)(\hat{\boldsymbol{\eta}}_n - \boldsymbol{\eta}_0) = \sqrt{n}\mathbb{P}_n\tilde{l}(\boldsymbol{\xi}_0) + o_p(1),
$$

where $\boldsymbol{\eta}'$ lies between $\hat{\boldsymbol{\eta}}_n$ and $\boldsymbol{\eta}_0$. Since $\hat{\boldsymbol{\xi}}_n$ is consistent and $\mathbb{P}(-\frac{\partial}{\partial\boldsymbol{\eta}}\tilde{l}(\boldsymbol{\xi}_0)) = \mathbb{P}(\tilde{l}(\boldsymbol{\xi}_0)\tilde{l}(\boldsymbol{\xi}_0)^{\top}) = \mathbf{I}_0$, we can conclude that

$$
\sqrt{n}(\hat{\boldsymbol{\eta}}_n - \boldsymbol{\eta}_0) = \mathbf{I}_0^{-1}\sqrt{n}\mathbb{P}_n\tilde{l}(\boldsymbol{\xi}_0) + o_p(1) \xrightarrow{d} N(0, \mathbf{I}_0^{-1}),
$$

where “ $\xrightarrow{d}$ ” denotes the convergence in distribution. The proof of Theorem 3 is completed.