Biometrics, 000 000 000

formation models and the multinomial logistic model can be estimated separately. This is another
important and desirable feature of the proposed EM algorithm.

To derive $E\{\tilde{Z}_{ikl}I(U_i = k)\}$ and $E\{\mu_{ik}I(U_i = k)\}$, we first note that for each $i$ and $k$, $\tilde{Z}_{ikl}$ with $l = 1, \dots, q_n$ and $\mu_{ik}$ are all latent variables conditional on $U_i = k$. Therefore, we first calculate the conditional expectations of $\tilde{Z}_{ikl}$'s and $\mu_{ik}$'s given $U_i = k$ and then calculate the expectation of $I(U_i = k)$ given all observed data and current estimates of parameters involved in the models, essentially reflecting the use of the law of iterated expectation. More explicitly,

$$
\begin{equation}
\begin{split}
E\{\tilde{Z}_{ikl} I(U_i = k)\} = & \left\{ \frac{\lambda_l \exp(\nu_k^\top z_{ki})}{\exp\{-G_k(W_{1ik})\} - \exp\{-G_k(W_{2ik})\}} \right. \\
& \qquad \times \int \frac{\mu_{ik}(\exp\{-\mu_{ik}W_{1ik}\} - \exp\{-\mu_{ik}W_{2ik}\})}{1 - \exp\{-\mu_{ik}(W_{2ik} - W_{1ik})\}} \phi(\mu_{ik} | \tilde{r}_k) \, d\mu_{ik} I(l_i < c_l \le r_i) \\
& \qquad \left. + \lambda_l \exp(\nu_k^\top z_{ki}) E(\mu_{ik}) I(c_l > r_i) \right\} I(r_i < \infty) e_{ikd_i a_i} \\
& \qquad + \lambda_l \exp(\nu_k^\top z_{ki}) E(\mu_{ik}) I(c_l > l_i) I(r_i = \infty) e_{ikd_i a_i},
\end{split}
\tag{6}
\end{equation}
$$

and

$$
\begin{equation}
\begin{split}
E\{\mu_{ik}I(U_i = k)\} = & \frac{\exp\{-G_k(W_{1ik})\} G'_k(W_{1ik}) - \exp\{-G_k(W_{2ik})\} G'_k(W_{2ik})}{\exp\{-G_k(W_{1ik})\} - \exp\{-G_k(W_{2ik})\}} I(r_i < \infty) e_{ikd_i a_i} \\
& + G'_k(W_{1ik}) I(r_i = \infty) e_{ikd_i a_i},
\end{split}
\tag{7}
\end{equation}
$$

$$
\text{where } W_{1ik} = \sum_{c_l \le l_i} \lambda_l \exp(\nu_k^\top z_{ki}), \text{ and } W_{2ik} = \sum_{c_l \le r_i} \lambda_l \exp(\nu_k^\top z_{ki}).
$$

In the derivations above, $e_{ik01}$ equals 0 for $k = 1, 2$ and $1$ for $k = 3$; $e_{ik10}$ equals 1 for $k = 1$ and
0 for $k = 2, 3$;

$$
e_{ik11} = \begin{cases} \frac{\tilde{f}_{ik} p_{ik}}{(\tilde{f}_{i1} p_{i1} + \tilde{f}_{i2} p_{i2})} & \text{for } k = 1, 2 \\ 0 & \text{for } k = 3; \end{cases} \tag{8}
$$

and

$$
e_{ik00} = \begin{cases} \frac{\tilde{f}_{ik} p_{ik}}{(\tilde{f}_{i2} p_{i2} + \tilde{f}_{i3} p_{i3})} & \text{for } k = 2, 3 \\ 0 & \text{for } k = 1. \end{cases} \tag{9}
$$

$$
\text{where } \tilde{f}_{ik} = \exp \left\{ -G_k \left[ \sum_{c_l \le l_i} \lambda_l \exp(\nu_k^\top z_{ki}) \right] \right\} - \exp \left\{ -G_k \left[ \sum_{c_l \le r_i} \lambda_l \exp(\nu_k^\top z_{ki}) \right] \right\}, \text{ and } p_{ik} =
$$