Biometrics, 000 000 000

brackets covering $\mathcal{A} \times \mathcal{D}$. Since $\exp(\nu_k^\top Z_k)$ is bounded by conditions (A1) and (A2), for any pair of $(\eta_1, \Lambda_1)$ and $(\eta_2, \Lambda_2)$, we have

$$
\begin{align*}
|l(\eta_1, \Lambda_1) - l(\eta_2, \Lambda_2)| &\le |l(\eta_1, \Lambda_1) - l(\eta_2, \Lambda_1)| + |l(\eta_2, \Lambda_1) - l(\eta_2, \Lambda_2)| \\
&\le a_1 \|\eta_1 - \eta_2\|_{\infty} + a_1 \sum_{j=1}^J \Delta_j \sum_{k \in \mathcal{K}_{D,A}} \left| \Lambda_1(V_j) \exp(\nu_{2k}^\top Z_k) - \Lambda_2(V_j) \exp(\nu_{2k}^\top Z_k) \right| \\
&\le a_1 \|\eta_1 - \eta_2\|_{\infty} + a_2 \sum_{j=1}^J \Delta_j \left| \Lambda_1(V_j) - \Lambda_2(V_j) \right| \\
&\le O(\varepsilon),
\end{align*}
$$

where $\|\cdot\|_{\infty}$ denotes the infinity norm, $a_1$ and $a_2$ are some positive constants. Thus, the bracketing number $N_{\llbracket}(\varepsilon, \mathcal{L}, L_2(P))$ is of the order $O(e^{1/\varepsilon}\varepsilon^{-s})$ for all $\varepsilon > 0$, and $\log N_{\llbracket}(\varepsilon, \mathcal{L}, L_2(P)) = O(1/\varepsilon)$ for $\varepsilon$ small enough.

Then, since $\mathbb{P}l(\xi)$ is maximized at $\xi = \xi_0$, its first derivative at $\xi_0$ is equal to 0. By Taylor expansion, we can conclude that for every $\xi$ in a neighborhood of $\xi_0$, $\mathbb{P}(l(\xi) - l(\xi_0)) \le -K_1 d^2(\xi, \xi_0)$, where $K_1$ is a positive constant. Since we have proved that $\log N_{\llbracket}(\varepsilon, \mathcal{L}, L_2(P)) = O(1/\varepsilon)$ for $\varepsilon$ small enough, we know $\int_0^{\varepsilon u} \sqrt{\log N_{\llbracket}(\varepsilon, \mathcal{L}, L_2(P))} \, d\varepsilon$, the bracketing integral $J_{\llbracket}(\varepsilon_u, \mathcal{L}, L_2(P))$, is of the order of $\varepsilon_u^{1/2}$. Therefore, the lemma 19.36 of van der Vaart (1998) gives

$$
E^* \sup_{d(\xi, \xi_0) < \varepsilon_u} \| \sqrt{n}(\mathbb{P}_n - \mathbb{P}) (l(\xi) - l(\xi_0)) \| = O(1) \varepsilon_u^{1/2} \left( 1 + \frac{\varepsilon_u^{1/2}}{\varepsilon_u^2 \sqrt{n}} K_2 \right),
$$

where $E^*$ is the outer expectation and $K_2$ is a positive constant. Let $\phi_n(\varepsilon_u) = \varepsilon_u^{1/2} \left(1 + \frac{\varepsilon_u^{1/2}}{\varepsilon_u^2 \sqrt{n}} K_2\right)$.
Note that $\phi_n(\varepsilon_u)/\varepsilon_u$ is a decreasing function, and $n^{2/3}\phi_n(n^{-1/3}) = O(\sqrt{n})$ for large $n$. In Theorem 1, we have proved the consistency of $\hat{\xi}_n$. Then, according to the theorem 3.4.1 of van der Vaart and Wellner (1996), we can conclude that

$$
d(\hat{\xi}_n, \xi_0) \triangleq \left\{ \|\hat{\eta}_n - \eta_0\|^2 + \int_{\tau_l}^{\tau_u} [\hat{\Lambda}_n(s) - \Lambda_0(s)]^2 f_V(s) ds \right\}^{1/2} = O_p(n^{-1/3}), \text{ where } f_V(s) \text{ denotes} \\
\text{the density function of the observation time } V. \text{ Thus, the proof of Theorem 2 is completed.}
$$

**Proof of Theorem 3:**