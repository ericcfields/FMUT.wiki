Permutation tests for multiple regression and factorial ANOVA aren’t as straightforward as for simpler designs. Permutation tests for simple designs are exact tests: they maintain the Type I error rate at exactly α. For some factorial designs—namely when more than one factor has more than two levels—an exact test is not possible. In these cases, there are several methods for implementing an approximate test that has a Type I error asymptotic to α as sample size increases and/or noise decreases.

For designs where an exact test is not possible, the FMUT uses the permutation of residuals method to conduct an approximate test. Simulation studies show that unless sample sizes are very small, this method generally maintains the Type I error rate at an acceptable level (Anderson & Ter Braak, 2003; Fields & Kuperberg, unpublished; Still & White, 1981; Winkler, Ridgway, Webster, Smith, & Nichols, 2014).

You can see which effects were calculated as exact tests in the `F_tests.exact_test` field of your `GND` or `GRP`.

For background on permutation tests for multiple regression and factorial ANOVA, see [References and Further Reading](./References-and-Further-Reading#permutation-tests-for-anova-factorial-designs-and-multiple-regression).
