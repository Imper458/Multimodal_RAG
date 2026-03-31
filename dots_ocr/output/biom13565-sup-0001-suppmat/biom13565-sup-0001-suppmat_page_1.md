Complier Causal Treatment Effect with Interval-Censored Data

# Web Appendix A: Additional Details About the Proposed Parameter Estimation

## Justifications for equation (4) in Section 3:

Since $D_i = 1$ and $A_i = 1$ imply $U_i = 1$ or 2, by Assumption 3 (i.e. independence of the instrument) and Assumption 7 (i.e. the conditional independence assumption for the observation times), we get

$$
\begin{align*} 
P(\Delta_{ij} = 1, D_i = 1, A_i = 1 | \mathbf{X}_i = \mathbf{x}_i, \mathbf{V}_i = \mathbf{v}_i) \\
&= \sum_{k=1,2} P(v_{ij} < T_i \le v_{i,j+1}, D_i = 1, A_i = 1, U_i = k | \mathbf{X}_i = \mathbf{x}_i) \\
&= P(v_{ij} < T_i \le v_{i,j+1} | U_i = 1, A_i = 1, \mathbf{X}_i = \mathbf{x}_i) P(U_i = 1 | A_i = 1, \mathbf{X}_i = \mathbf{x}_i) P(A_i = 1 | \mathbf{X}_i = \mathbf{x}_i) \\
&\quad + P(v_{ij} < T_i \le v_{i,j+1} | U_i = 2, A_i = 1, \mathbf{X}_i = \mathbf{x}_i) P(U_i = 2 | A_i = 1, \mathbf{X}_i = \mathbf{x}_i) P(A_i = 1 | \mathbf{X}_i = \mathbf{x}_i) \\
&= P(v_{ij} < T_i \le v_{i,j+1} | U_i = 1, \mathbf{X}_i = \mathbf{x}_i) P(U_i = 1 | \mathbf{X}_i = \mathbf{x}_i) P(A_i = 1 | \mathbf{X}_i = \mathbf{x}_i) \\
&\quad + P(v_{ij} < T_i \le v_{i,j+1} | U_i = 2, D_i = 1, \mathbf{X}_i = \mathbf{x}_i) P(U_i = 2 | \mathbf{X}_i = \mathbf{x}_i) P(A_i = 1 | \mathbf{X}_i = \mathbf{x}_i),
\end{align*}
$$

where $v_{ij}$ denotes the jth component of $\mathbf{v}_i$. The second equality above utilizes the fact that $\{U_i = k, A_i = 1\}$ is equivalent to $\{D_i = 1, U_i = k, A_i = 1\}$ when $k = 1, 2$. The third equality follows from Assumption 3 and the equivalence between $\{U_i = 2, A_i = 1\}$ and $\{U_i = 2, D_i = 1\}$.

## Detailed justifications of the proposed EM algorithm

For parameter estimation, we propose an EM algorithm with the use of Poisson latent variables to maximize the observed data likelihood function with complex form.

Recall that the observed data likelihood function takes the form,

$$
L_0(\xi) = \prod_{d_i=a_i=1} (f_{i1} p_{i1} + f_{i2} p_{i2}) \prod_{d_i=0, a_i=1} f_{i3} p_{i3} \prod_{d_i=1, a_i=0} f_{i1} p_{i1} \prod_{d_i=a_i=0} (f_{i2} p_{i2} + f_{i3} p_{i3}),
$$

where $f_{ik} = \exp\{-G_k[\Lambda(l_i) \exp(\nu_k^\top \mathbf{z}_{ki})]\} - \exp\{-G_k[\Lambda(r_i) \exp(\nu_k^\top \mathbf{z}_{ki})]\}$ and $p_{ik}(\theta) = \frac{\exp(\theta_k^\top \tilde{\mathbf{x}}_i)}{1+\exp(\theta_1^\top \tilde{\mathbf{x}}_i)+\exp(\theta_3^\top \tilde{\mathbf{x}}_i)}$ for $k = 1, 2, 3$.

We begin with considering the likelihood function which treats each $U_i$ as observable, and such