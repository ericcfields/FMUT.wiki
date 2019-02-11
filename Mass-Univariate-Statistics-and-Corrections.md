## Contents

* [The multiple comparisons problem in ERP research](./Mass-univariate-statistics-and-corrections#the-multiple-comparisons-problem-in-erp-research)
* [The mass univariate approach](./Mass-univariate-statistics-and-corrections#the-mass-univariate-approach)
* [Corrections](./Mass-univariate-statistics-and-corrections#corrections)
  * [Permutation-based *F*max](./Mass-univariate-statistics-and-corrections#permutation-based-fmax)
  * [Permutation-based cluster mass](./Mass-univariate-statistics-and-corrections#permutation-based-cluster-mass)
  * [False discovery rate (FDR)](./Mass-univariate-statistics-and-corrections#false-discovery-rate-fdr)
* [Permutation tests for factorial ANOVA](./Mass-univariate-statistics-and-corrections#permutation-tests-for-factorial-anova)
  * [How FMUT calculates effects in factorial designs](./Mass-univariate-statistics-and-corrections#how-fmut-calculates-effects-in-factorial-designs)

# The multiple comparisons problem in ERP research

When time windows or spatial ROIs for analysis are chosen on the basis of where effects are observed in the data, this introduces an implicit multiple comparisons problem. It is as if the researchers performed a significance test at every possible time window and then chose only the most significant test to report. Obviously this significantly inflates the Type I error rate (see [Luck & Gaspelin, 2017](./References-and-Further-Reading#the-issue-of-multiple-comparisons-and-biased-statistics-in-erp-analysis)).

On the other hand, by choosing time windows exclusively a priori, we will have low power to detect effects that aren't exactly where we expected, and we will not be able to detect effects wholly outside our a priori time windows at all. Contrary to common wisdom, low power doesn't just mean we are unable to detect effects, it also increases the false discovery rate and lowers confidence in effects we do find ([Ioannidis, 2005; Colquhoun, 2014, Button et al. 2013](./References-and-Further-Reading#power-multiple-comparisons-researcher-degrees-of-freedom-and-replicability)).

In addition to choice of time windows, the usual need to examine multiple time windows and multiple electrodes/regions, either as separate analyses or as factors in an ANOVA, increases the number of statistical tests which also increases the multiple comparison problem, even if time windows and regions are chosen a priori ([Luck & Gaspelin, 2017](./References-and-Further-Reading#the-issue-of-multiple-comparisons-and-biased-statistics-in-erp-analysis)).

A combination of increased Type I error rate and low power can easily lead to a situation in which an observed statistically significant effect is more likely to be false than true ([Ioannidis, 2005](./References-and-Further-Reading#power-multiple-comparisons-researcher-degrees-of-freedom-and-replicability)). With traditional mean time window and spatial region approaches to analyzing ERP data, we face a catch-22 between power and Type I error rate, and more generally between flexibility and reliability. The advantage of the mass univariate approach is to explicitly deal with the multiple comparisons problem while having sufficient power and flexibility to detect effects when we aren't sure exactly where they will be a priori.

# The mass univariate approach

The mass univariate approach to analyzing ERPs involves conducting a statistical test (e.g., a *t*-test or ANOVA) at each time point and electrode of interest, and then applying some sort of correction to control the Type I error and/or false discovery rate.

This approach has the advantage of making explicit the often otherwise implicit multiple comparison problem in ERP research. The mass univariate approach also has the advantage of offering a more natural and sensitive way to test the temporal and spatial extent of effects than traditional factorial ANOVA approaches. (It is especially preferable to using electrode or region as a factor in an ANOVA, as this violates the assumption of the ANOVA that all observations are independent.)

The key to the mass univariate approach is to use a multiple comparisons correction that allows sufficient power to detect real effects (as opposed to, for example, Bonferroni or Šidák corrections, which have very low power with a large number of comparisons). The primary methods used to achieve this are permutation-based tests and false discovery rate corrections.

# Corrections

The FMUT implements three main corrections. These are described briefly here, but more detailed description and discussion can be found in [Luck (2014)](./References-and-Further-Reading#introduction-and-overview-of-mass-univariate-statistics-and-corrections-for-erp-data) and [Groppe et al. (2011a)](./References-and-Further-Reading#introduction-and-overview-of-mass-univariate-statistics-and-corrections-for-erp-data).

### Permutation-based *F*max 

This correction uses a permutation approach to estimate the null distribution for *F*max--that is, the expected distribution of the largest *F*-value across the time points and electrodes of interest if the null hypothesis were true. Observed *F*-values exceeding the 1 - α percentile of the distribution are considered significant.

The *F*max correction is conceptually similar to a Bonferroni or Šidák correction. In fact, if the values observed at each time point and electrode were statistically independent, the distribution of *F*max could be calculated from the Šidák inequality. However, the data at nearby electrodes and time points will be positively correlated; the permutation based *F*max approach will therefore provide a less severe correction (and greater power) while maintaining the Type I error rate.

This provides strong family-wise error control: the maximum probability that you will commit a Type I error at even one electrode/time point is α. This means you can have confidence in each significant electrode/time point. The downside is that this test is relatively stringent: it will significantly underestimate the true spatial and temporal extent of an effect.

In terms of detecting whether an effect exists at all (as opposed to accurately assessing its extent), the *F*max approach will generally have less power than the cluster mass approach for (spatially and temporally) widely distributed effects, but will have greater power for focal effects (see [Simulation Results](./Simulation-Results) and [Groppe et al., 2011b](./References-and-Further-Reading#introduction-and-overview-of-mass-univariate-statistics-and-corrections-for-erp-data)).

In the FMUT, this correction is implemented via the `FmaxGND` and `FmaxGRP` functions.

### Permutation-based cluster mass

This correction is based on testing clusters for significance, rather than individual electrodes/time points. First, some threshold for cluster inclusion is defined; often this is the *F*-value that would be significant with no correction. Spatially and temporally adjacent points that exceed this threshold are considered a cluster. A cluster mass statistic is calculated by summing all the *F*-values in a cluster. The null distribution for the cluster mass statistic is estimated via a permutation approach, and observed clusters exceeding the 1 - α percentile of the distribution are considered significant.

This provides weak family-wise error control: if no significant effects are present, the probability of a a significant cluster is α. However, significance applies only to a cluster as a whole: you cannot reject the null at individual electrodes/time points within a cluster with a specified probability of error or level of confidence.

The cluster mass approach has the best power of the three corrections described here for effects that are relatively broadly distributed across the scalp and time; however, it can have poor power for focal effects (see [Simulation Results](./Simulation-Results) and [Groppe et al., 2011b](./References-and-Further-Reading#introduction-and-overview-of-mass-univariate-statistics-and-corrections-for-erp-data)).

In the FMUT, this correction is implemented via the `FclustGND` and `FclustGRP` functions.


### False discovery rate (FDR)

Traditional multiple comparisons corrections are based around the idea of controlling the probability of a Type I error across tests. The false discovery rate approach instead controls the *proportion* of significant effects that are Type I errors. For example, let's say you conduct a test of two conditions at electrode Pz. You use an FDR correction and set the false discovery rate at .05. You find significant differences at all time points from 300 to 500 ms. Assuming a sampling rate of 500 Hz, this is 100 significant time points. The FDR approach means that you would assume that approximately 5 of these (i.e., 5% of 100) are false positives (like any probabilistic test, the actual number of false positives will vary—5% is a long-run average).

Like the cluster mass approach, this is weak control of the family-wise error rate. If the null is true at *all* electrodes/time points tested, there is only a 5% chance of a Type I error. However, if significant effects are present, you cannot assume that all significant electrodes/time points reflect a true difference. In practice, this is often fine. For example, in the case described in the previous paragraph, you may conclude that an N400 effect is present, and the fact that 5% of the time points you rejected were actually false positives has very little bearing on this interpretation.

Simulation work suggests the FDR approach has less power than the cluster mass approach for broadly distributed effects and less power than the *F*max approach for focal effects (see [Simulation Results](./Simulation-Results) and [Groppe et al., 2011b](./References-and-Further-Reading#introduction-and-overview-of-mass-univariate-statistics-and-corrections-for-erp-data)).

In the FMUT, this correction is implemented via the `FfdrGND` and `FfdrGRP` functions.

# Permutation tests for factorial ANOVA

Permutation tests for multiple regression and factorial ANOVA aren’t as straightforward as for simpler designs. Permutation tests for simple designs are exact tests: they maintain the Type I error rate at exactly α. For some factorial designs an exact test is not possible. In these cases, there are several methods for implementing an approximate test that has a Type I error rate asymptotic to α.

For designs where an exact test is not possible, the FMUT uses the permutation of residuals method to conduct an approximate test. Simulation studies show that this method generally maintains the Type I error rate at an acceptable level (see [Simulation Results](./https://github.com/ericcfields/FMUT/wiki/Simulation-Results) and Anderson & Ter Braak, 2003; Still & White, 1981; Winkler, Ridgway, Webster, Smith, & Nichols, 2014).

You can see which effects were calculated as exact tests in the `F_tests.exact_test` field of your `GND` or `GRP`.

For background on permutation tests for factorial ANOVA, see [Permutation tests for ANOVA, factorial designs, and multiple regression](./References-and-Further-Reading#permutation-tests-for-anova-factorial-designs-and-multiple-regression) on the [References and Further Reading](./References-and-Further-Reading) page.

### How FMUT calculates effects in factorial designs

FMUT reduces the data to the simplest design that can calculate an equivalent test ([Welch, 1990](./References-and-Further-Reading#permutation-tests-for-anova-factorial-designs-and-multiple-regression)). For example, take the test of the AxB interaction in a within-subjects design where A has 3 levels and B has 2 levels. You can subtract across the levels of B within each level of A and each subject. You can then conduct a one-way ANOVA comparing these differences across the levels of A. For the unpermuted data this is equivalent to the two-way interaction: it will give the same *F*-value and the same parametric *p*-value. In the case of a permutation test, reducing to a one-way design means you can conduct an exact test rather than needing an approximate method.

FMUT reduces data via the following steps:
1. Average (within subjects and levels of the other factors) across all within-subjects factors not involved in an effect.
2. For interaction effects, iteratively subtract (within subjects and levels of the other factors) across any factors with 2 levels.

The permutation test is then calculated as follows:
* For effects where this approach allows for reduction to a one-way design, a one-way permutation ANOVA is conducted which gives an exact test. 
* For effects in the presence of a between-subjects effect that is not involved in the effect being tested (e.g., fully within-subject main effects and interactions in the context of a design that also contains a between subjects factor), the method of restricted permutation is used ([Anderson & ter Braak, 2003](./References-and-Further-Reading#permutation-tests-for-anova-factorial-designs-and-multiple-regression)). That is, permutations occur only within subjects so that the between-subjects effect is held constant. Note, however, that this does not hold interactions with the between-subjects factor constant, and thus does not guarantee an exact test of lower-order effects if such an interaction is present.
* For interaction effects that cannot be reduced to a one-way design, the method of permutation of residuals is used ([Anderson & ter Braak, 2003](./References-and-Further-Reading#permutation-tests-for-anova-factorial-designs-and-multiple-regression)). That is, lower-order effects are subtracted from the data to form residuals, and these residuals are permute with the interaction effect calculated each time. Because the subtracted effects are only estimates of the true population effects, this provides an approximate test. Simulation studies shows that this approach controls the Type I error rate at acceptable levels (Anderson & Ter Braak, 2003; Fields & Kuperberg, 2018; Still & White, 1981; Winkler, Ridgway, Webster, Smith, & Nichols, 2014).
