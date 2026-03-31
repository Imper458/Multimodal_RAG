Complier Causal Treatment Effect with Interval-Censored Data

substantially larger bias than the proposed method when the event times are subject to censoring by wide intervals. This observation endorses the importance of appropriately accounting for interval censoring in the IV analysis.

[Table 1 about here.]

*Details about simulation studies evaluating the proposed second-stage estimation*

We evaluate the estimation of CESP($t$ | **X**) and its unconditional counterpart, CESP($t$), with **X** = (1, 0.5)ᵀ and $t$ = 1, 2, 3, 4, under the proportional hazards modeling (i.e. $\tilde{r}_k = 0$) and the proportional odds modeling (i.e. $\tilde{r}_k = 1$). At a given $t$, the true value of CESP($t$) is obtained via large-sample approximation based on 100, 000 simulated data. The simulation results for CESP($t$ | **X**) and CESP($t$) are presented in Web Table 2, including their true values (True-Value), the empirical biases (EmpBias), empirical standard deviations (EmpSD), average standard error estimates (EstSE), and the empirical coverage probabilities of 95% confidence intervals (CP95). The standard error estimates are calculated via nonparametric bootstrapping with the bootstrap sample size 100. It is clear that the proposed method yields virtually unbiased estimates for CESP($t$ | **X**) and CESP($t$) at all different $t$'s, the standard error estimates agree with the empirical standard deviations, and the empirical coverage probabilities are close to the nominal value. These numerical results suggest good finite-sample performance of the proposed second-stage estimation.

[Table 2 about here.]

*Additional details about the PLCO dataset*

For the analysis of the PLCO study, we focus on the colorectal cancer screening data. We perform the proposed IV analysis with 12 covariates, including Race (1 for African American and 0 otherwise), Sex (1 for male and 0 female), Education (1 for at least college and 0 otherwise), Employment (1 for working and 0 for unemployed or retired), Cancer (1 for having immediate family