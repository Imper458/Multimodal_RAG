Complier Causal Treatment Effect with Interval-Censored Data

and note that condition (A4) implies $\exp(-G(x)) < K(1+x)^{-\rho_0}$, then we have that

$$
\begin{align*}
\liminf_n \mathbb{P}_n l(\hat{\eta}_n, \hat{\Lambda}_n) &\le \limsup_n \mathbb{P}_n \Delta_J \log \left\{ \sum_{k \in \mathcal{K}_{D,A}} \exp(-G_k [\hat{\Lambda}_n(V_J) \exp(\hat{\nu}_k^\top Z_k)]) p_k(\hat{\theta}_n) \right\} \\
&\le \limsup_n \mathbb{P}_n \Delta_J \log \left\{ \sum_{k \in \mathcal{K}_{D,A}} \exp(-G_k [\hat{\Lambda}_n(V_J)a]) p_k(\hat{\theta}_n) \right\} \\
&< - \limsup_n \mathbb{P}_n \Delta_J \rho_0 \{1 + \hat{\Lambda}_n(V_J)a\} + \log(K) \\
&\le - \limsup_n \mathbb{P}_n \Delta_J I(V_J = \tau_u) \rho_0 \{1 + \hat{\Lambda}_n(\tau_u)a\} + \log(K)
\end{align*}
$$

Therefore, $\limsup_n \mathbb{P}_n \Delta_J I(V_J = \tau_u) \rho_0\{1 + \hat{\Lambda}_n(\tau_u)a\} \le O(1)$, which implies $\limsup_n \hat{\Lambda}_n(\tau_u) < \infty$ with probability one.

By Helly's selection theorem and the compactness of the parameter space, for any subsequence of $\hat{\eta}_n$ and $\hat{\Lambda}_n$, $\hat{\eta}_n$ converges to $\eta_*$, and $\hat{\Lambda}_n$ converges to some $\Lambda_*$ on $[\tau_l, \tau_u]$. By following the similar arguments given in Zeng et al. (2016), we have $l(\eta_*, \Lambda_*) = l(\eta_0, \Lambda_0)$ with probability one. Then, we have $\eta_* = \eta_0$ and $\Lambda_* = \Lambda_0$ due to the model identification result given in the Lemma 1 above. Because $\Lambda(t)$ is continuous, we can conclude $\|\hat{\eta}_n - \eta_0\| \to 0$, and $\sup_{t \in [\tau_l, \tau_u]} |\hat{\Lambda}_n(t) - \Lambda_0(t)|$ almost surely, which completes the proof of Theorem 1.

**Proof of Theorem 2:**

Let $\mathcal{L} = \{\log L(\eta, \Lambda) \mid \nu_k \in \mathcal{E}_k, \theta_k \in \mathcal{B}_k, \Lambda \in \text{BV}[\tau_l, \tau_u]\}$ and $P$ be any probability measure on the sample space, We first show that $\log N_{\text{[\textit{i}]}}(\varepsilon, \mathcal{L}, L_2(P)) = O(1/\varepsilon)$ for $\varepsilon$ small enough.

For some sufficient large number $K$, let $\mathcal{A} = \{\Lambda : K^{-1} < \Lambda < K\}$, its $\varepsilon$-bracketing number is of the order of $O(e^{1/\varepsilon})$ (van der Geer, 2002). That is, there exists a set of functions, $(\Lambda_{\iota}^L, \Lambda_{\iota}^U)$, such that $\|\Lambda_{\iota}^U - \Lambda_{\iota}^L\|_2 \le \varepsilon$ and $\Lambda_{\iota}^L \le \Lambda \le \Lambda_{\iota}^U$ for some $\iota$. Furthermore, there are $O(\varepsilon^{-s})$ number of brackets covering $\mathcal{D}$, the parameter space for $\eta$, such that the difference between any two $\eta$ within the same bracket is smaller than or equal to $\varepsilon$. In the above, $s$ is the dimension of the finite dimensional vector $\eta$ and is defined in condition (A1). Therefore, there are $O(e^{1/\varepsilon}) \times O(\varepsilon^{-s})$