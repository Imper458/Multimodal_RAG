Biometrics, 000 000 000

study participants' post-randomization treatment selections depend on some measured risk factors and possibly unmeasured confounders.

Web Table 10 gives the results on the conditional mean of each covariate conditional on the random intervention assignment, denoted by $P(X | A)$, the standardized difference of $P(X | A = 1)$ versus $P(X | A = 0)$, and the p-values obtained from Chi-square tests. We observe from Web Table 10 that most of measured covariates are quite similar or balanced between the randomly assigned intervention and usual care groups. This observation supports the validity of the selected IV.

[Table 9 about here.]

[Table 10 about here.]

## Web Appendix D: Remarks

In this work, we tackle the problem of estimating causal treatment effect with interval-censored outcomes. We employ the nonparametric maximum likelihood technique to estimate the complier causal treatment effect. This allows us to effectively utilize the available information on event times which can be substantially limited by interval censoring. It is worth noting that the proposed method adopts the standard latent class framework of IV analyses, where the compliance classes are solely defined by comparing the binary IV and the binary variable indicating the actual treatment. Therefore, the new method is useful to address all-or-none treatment noncompliance in a randomized clinical trial but is not applicable to scenarios, where the compliance status evolves over time according to post-treatment outcomes.

One limitation of our method is that though we are only interested in the complier causal treatment effect, we impose models for all latent compliance classes. A potential strategy to avoid modeling of the latent compliance classes other than the complier subgroup is to adapt Abadie et al. (2002)'s general weighting scheme, which was applied to randomly right censored data under the